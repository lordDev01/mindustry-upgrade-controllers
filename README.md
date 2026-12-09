# Mindustry Logic — Reconstructor & Payload Management System

> **MadeBylorD — Version 1.3**  
> Gerenciador de fábricas, reconstrutores e transporte de unidades em Mindustry Logic (mlog).

## Visão geral

Este script usa um Logic Processor para coordenar uma cadeia de reconstrução. Ele percorre os edifícios conectados, identifica fábricas e reconstrutores, resolve qual unidade cada reconstrutor deve produzir e organiza o transporte dos payloads.

Os três fluxos principais são:

1. **Com táxi:** uma unidade transportadora recolhe o payload e o leva ao reconstrutor.
2. **Sem táxi:** o próprio payload é conduzido até o destino e inserido com `payEnter`.
3. **Recuperação:** unidades transportadoras que deixam de avançar podem ser registradas e atendidas por uma unidade de suporte.

Há ainda suporte a coordenadas de entrega personalizadas e a uma rota especial para `Payload Conveyor` e `Payload Router`.

### Arquitetura resumida

```mermaid
flowchart TD
    A[Logic Processor] --> B[Percorrer links]
    B --> C[Identificar fábrica e configuração]
    C --> D[Resolver unidade-base]
    D --> E[Associar reconstrutores]
    E --> F{Fluxo aplicável}
    F -->|Táxi| G[Selecionar transportador]
    G --> H[Recolher e transportar payload]
    F -->|Sem táxi| I[Conduzir payload diretamente]
    H --> J[Entregar no destino]
    I --> K[payEnter / rota de conveyor]
    J --> L[Verificar estados e travamentos]
    K --> L
    L --> M[Atualizar tabelas e repetir]
    M --> B
```

---

## 1. Montagem e ordem dos links

A ordem em que os edifícios são conectados ao Logic Processor faz parte da configuração do sistema. O programa usa a sequência dos links para associar cada grupo de reconstrutores à fábrica anterior.

Procedimento:

1. Conecte uma fábrica: `Air Factory`, `Ground Factory` ou `Naval Factory`.
2. Configure-a com a unidade-base desejada.
3. Conecte os reconstrutores que devem atualizar essa unidade.
4. Para criar outro grupo, conecte outra fábrica e, em seguida, seus reconstrutores.
5. Conecte também os `Payload Conveyors` ou `Payload Routers` usados pela linha, quando aplicável.

Exemplo:

```text
Logic Processor
├── Air Factory (Flare)
│   ├── Additive Reconstructor
│   ├── Multiplicative Reconstructor
│   └── Exponential Reconstructor
├── Ground Factory (outra unidade-base)
│   ├── Additive Reconstructor
│   └── Tetrative Reconstructor
└── Payload Conveyor / Payload Router
```

Os reconstrutores herdam a unidade-base da fábrica encontrada anteriormente, até que outra fábrica seja processada. Portanto, mudar a ordem dos links pode mudar a associação entre fábrica, unidade e reconstrutor.

## 2. Configuração inicial

Os parâmetros são definidos no início do código:

| Variável | Padrão | Função |
|---|---:|---|
| `upgraderTypeSel` | `null` | Seleção manual opcional da unidade-base. Em `null`, usa a configuração da fábrica. |
| `maxTaxiDistance` | `250` | Distância máxima para associar um payload que requer táxi ao reconstrutor. |
| `maxPayloadDistance` | `250` | Distância máxima para associar payloads que não usam táxi. |
| `defaultDropDist` | `15` | Afastamento do ponto de entrega padrão em relação ao destino. |
| `safeDropZoneRadius` | `6.5` | Raio usado para verificar a zona de entrega. |
| `distToDropStuckUnits` | `1.5` | Distância de aproximação ao soltar payloads recuperados. |
| `minPower%` | `8` | Limite percentual de energia armazenada/capacidade da rede. |
| `taxiService` | `1` | Habilita o caminho de transporte com táxis. |
| `ignoreStuckUnits` | `0` | Controla o tratamento alternativo de unidades travadas. |

O código divide `minPower%` por 100, convertendo o valor inicial 8 em 0,08.

### 2.1 Seleção da unidade-base

Com `upgraderTypeSel = null`, o script lê `@config` da fábrica, obtém o ID do conteúdo e usa `lookup unit` para resolver a unidade correspondente. A seleção manual permite fornecer uma unidade-base alternativa.

### 2.2 Resolução do nível do reconstrutor

O tipo de reconstrutor determina o deslocamento aplicado ao ID da unidade-base:

| Reconstrutor | Cálculo de `upgraderID` |
|---|---:|
| Additive | `unitBaseID + 0` |
| Multiplicative | `unitBaseID + 1` |
| Exponential | `unitBaseID + 2` |
| Tetrative | `unitBaseID + 3` |

Em seguida, `lookup unit upgraderType upgraderID` resolve o tipo de unidade esperado naquele reconstrutor. Esse mapeamento depende dos IDs de conteúdo do jogo e deve ser revalidado se a organização dos conteúdos mudar entre versões.

## 3. Identificador e flags

O processador calcula um identificador a partir das próprias coordenadas:

```mlog
op mul ff 1000 @thisx
op add ff ff @thisy
op floor ff ff @thisy
op add ff1 ff 1
op sub ff2 ff 1
op add ff3 ff 2
```

Assim, `ff` deriva de `1000 × @thisx + @thisy`; `ff1`, `ff2` e `ff3` são, respectivamente, `ff + 1`, `ff - 1` e `ff + 2`.

| Flag | Papel observado |
|---|---|
| `ff` | Identificador principal de reserva/associação do processador. |
| `ff1` | Marcador auxiliar em etapas de entrega, retorno e recuperação. |
| `ff2` | Marcador auxiliar em verificações e transições do fluxo sem táxi. |
| `ff3` | Marcador de etapa especial, inclusive no tratamento próximo a payload conveyors. |

As flags formam uma máquina de estados distribuída entre as unidades. Elas ajudam a verificar se uma unidade ainda pertence ao fluxo esperado, enquanto as tabelas mantêm as referências dos objetos.

**Atenção:** flags derivadas de coordenadas podem colidir com as de outro processador. Teste mapas com vários processadores semelhantes.

## 4. Varredura dos edifícios

O programa percorre os links com `getlink` e identifica os tipos de edifício por `@type`.

### Fábricas

Reconhece `@air-factory`, `@ground-factory` e `@naval-factory`. A configuração é lida por `sensor factoryConfig link @config`. A unidade-base resolvida permanece como contexto para os reconstrutores seguintes.

### Reconstrutores

Para cada reconstrutor, o código calcula `upgraderID`, resolve `upgraderType` e usa esse tipo para validar e procurar os payloads adequados.

### Payload Conveyor e Payload Router

Ao encontrar `@payload-conveyor` ou `@payload-router`, o script ativa `managePayloads` e guarda o contexto do link. Isso habilita uma rota especial que consulta o bloco associado à posição da unidade, usa `pathfind`, `within`, `stop` e `payEnter` para realizar a inserção junto ao edifício de payload.

## 5. Tabelas e vagas de trabalho

Como o mlog não oferece arrays tradicionais neste formato, o programa simula tabelas com variáveis numeradas e saltos calculados por `@counter`.

| Variáveis | Conteúdo |
|---|---|
| `loader1` … `loader13` | Unidades transportadoras associadas às vagas. |
| `payload1` … `payload13` | Payload em transporte. |
| `Dest1` … `Dest13` | Reconstrutor/destino correspondente. |
| `noTaxiPayload1` … `noTaxiPayload13` | Payloads no fluxo sem táxi. |
| `noTaxiDest1` … `noTaxiDest13` | Destinos do fluxo sem táxi. |
| `support1` … `support13` | Unidades de suporte para recuperação. |
| `stuck.unit1` … `stuck.unit13` | Payloads/unidades registrados como travados. |
| `dest.tt1` … `dest.tt13` | Destinos originais dos casos registrados. |

**Limite implementado:** embora a mensagem de ajuda impressa pelo programa diga que o limite é 16, as tabelas explícitas e o índice do código cobrem 13 vagas (índices 0 a 12). Portanto, a capacidade confirmável nesta versão é 13, não 16.

## 6. Verificação de energia

Para cada reconstrutor, o programa lê:

- `@powerNetCapacity`: capacidade da rede;
- `@powerNetStored`: energia armazenada.

Calcula então:

```mlog
op div PowerNet% NetStored NetCap
```

O resultado é comparado com `minPower%`. Isso mede a fração de energia armazenada em relação à capacidade da rede; não é uma medição direta da potência instantânea disponível.

O código não verifica explicitamente se `NetCap` é zero antes da divisão. Uma proteção contra capacidade zero é recomendável caso essa situação possa ocorrer.

## 7. Fluxo A — transporte com táxi

Quando o caminho com táxi está habilitado e se aplica ao tipo de unidade, o script procura uma unidade transportadora compatível com o tamanho do payload.

A seleção observada usa:

| Tamanho do payload | Táxi selecionado |
|---|---|
| Menor que 2.5 | `@mega` |
| De 2.5 até menor que 4.5 | `@quad` |
| 4.5 ou maior | `@oct` |

O fluxo geral é:

1. Encontrar o payload do tipo esperado.
2. Validar existência, estado de vida, controle e flag.
3. Verificar a distância até o reconstrutor usando `maxTaxiDistance`.
4. Reservar o payload e procurar um táxi disponível.
5. Fazer o táxi recolher o payload com `payTake`.
6. Conduzi-lo ao destino.
7. Soltar o payload com `payDrop`.
8. Atualizar flags e referências da vaga.

O código também valida se a unidade transportadora já está ocupada ou reservada por outro fluxo, evitando reutilizar uma unidade incompatível.

### 7.1 Ponto de entrega padrão e personalizado

O ponto padrão é calculado usando a rotação do destino (`@rotation`) e as funções seno/cosseno. O deslocamento é controlado por `defaultDropDist`.

O código também consulta a unidade aliada controlada pelo jogador via radar e lê `@shootX`, `@shootY` e `@shooting`. Um disparo próximo ao processador seleciona o comportamento padrão; um disparo em outra posição define `dropx` e `dropy` como coordenadas personalizadas.

Antes da entrega, `within` e `safeDropZoneRadius` verificam a proximidade da zona. O código controla tentativas por `unitDropAttempts` e usa um intervalo de aproximadamente 555 ms em `Droptt.time` para uma nova tentativa/recuperação.

## 8. Fluxo B — entrega sem táxi

Os payloads desse caminho são armazenados em `noTaxiPayloadN`, com seus destinos em `noTaxiDestN`.

Antes de agir, o script verifica se o payload ainda existe, se não está morto, se seu estado de controle é aceitável, se o tipo corresponde a `upgraderType` e se a flag indica um estado válido. A distância até o destino é comparada com `maxPayloadDistance`.

Quando elegível, a unidade é conduzida até o reconstrutor e o código tenta executar `payEnter`. O estado do edifício é acompanhado por `@payloadCount`, e as flags são atualizadas de acordo com o avanço do fluxo.

### 8.1 Rota especial de conveyor/router

Quando `managePayloads` está ativo, o script:

1. consulta o bloco relacionado à posição da unidade com `getBlock`;
2. compara o bloco encontrado com o destino registrado;
3. ativa `boost` quando necessário;
4. usa `pathfind` para aproximar a unidade do conveyor/router;
5. marca a etapa com `ff3`;
6. verifica proximidade com `within`, interrompe o movimento com `stop` e tenta `payEnter`.

Esse caminho é separado da entrega direta comum porque precisa considerar a posição e o estado do edifício de payload.

## 9. Detecção e recuperação de unidades travadas

O código mantém tabelas separadas para registrar situações em que uma unidade de transporte deixa de avançar.

### 9.1 Detecção

A posição anterior é salva em `prev.stepX` e `prev.stepY`. Depois de um intervalo controlado por `cooldown`, a posição é lida novamente e o deslocamento é calculado com `op len`.

Quando a distância calculada é zero, a unidade é tratada como potencialmente travada e o programa segue para as verificações de fila e recuperação. O critério detecta ausência exata de movimento entre as leituras; não mede velocidade baixa dentro de uma tolerância.

### 9.2 Registro e unidade de suporte

O caso guarda a unidade de suporte, o payload/unidade travado e o destino original em `supportN`, `stuck.unitN` e `dest.ttN`.

A classe de suporte é selecionada pelo tamanho do payload usando a mesma divisão observada no fluxo de táxi: `@mega`, `@quad` ou `@oct`. Uma unidade disponível é então vinculada ao caso.

### 9.3 Recolher e reposicionar

A unidade de suporte tenta recolher o payload com `payTake`, aproximar-se do destino e soltá-lo com `payDrop`. A aproximação usa `distToDropStuckUnits` para não exigir que a unidade ocupe exatamente o centro do edifício. A lógica de entrega padrão/personalizada também é reaproveitada.

## 10. Sub-rotinas com @counter

O script simula chamadas de sub-rotina salvando o contador atual em `return`, saltando para um bloco auxiliar e retornando ao endereço salvo:

```mlog
set return @counter
op add @counter @counter 1
op add @counter @counter 1
jump 171 always x false

; bloco auxiliar

set @counter return
```

Os seletores de `loader1` a `loader13`, `prevStored` e `noTaxiPayload1` a `noTaxiPayload13` usam deslocamentos calculados pelo índice para acessar a variável correspondente.

Os comandos `end` separam trechos alcançados por saltos. Portanto, o arquivo não deve ser interpretado como uma sequência linear simples: há rotinas auxiliares que só executam quando o fluxo salta até elas.

## 11. Ciclo geral de execução

Uma passagem do programa pode ser resumida assim:

1. Calcula as flags do processador e converte o limite de energia em fração.
2. Percorre os links e identifica fábricas, reconstrutores e edifícios de payload.
3. Resolve a unidade-base e o tipo esperado em cada reconstrutor.
4. Recupera as referências da vaga atual nas tabelas.
5. Verifica a condição de energia quando aplicável.
6. Decide entre transporte com táxi, entrega direta ou gerenciamento de conveyor/router.
7. Atualiza flags e tabelas.
8. Verifica unidades travadas e tenta recuperá-las quando aplicável.
9. Limpa variáveis temporárias e reinicia índices para a próxima passagem.

O salto final retorna o contador a uma região anterior do programa, mantendo o gerenciamento em ciclo.

## 12. Instruções de unidade mais relevantes

| Instrução | Uso |
|---|---|
| `ubind` | Vincula o processador a uma unidade. |
| `sensor` | Lê tipo, posição, tamanho, flags, controle e dados de payload. |
| `ucontrol flag` | Marca uma unidade com um estado numérico. |
| `ucontrol move` | Move uma unidade para coordenadas. |
| `ucontrol pathfind` | Solicita deslocamento com busca de caminho. |
| `ucontrol within` | Verifica se a unidade está dentro de um raio. |
| `ucontrol payTake` | Tenta recolher um payload. |
| `ucontrol payDrop` | Tenta soltar um payload. |
| `ucontrol payEnter` | Tenta inserir o payload em um edifício compatível. |
| `ucontrol getBlock` | Consulta o bloco associado à posição da unidade. |
| `ucontrol boost` | Ativa ou desativa o impulso. |
| `ucontrol stop` | Interrompe o movimento/controlador naquela etapa. |
| `ucontrol unbind` | Libera a unidade do controle lógico. |

## 13. Pontos de atenção e limitações

- **Limite divergente:** a mensagem inicial diz 16, mas as tabelas e índices explícitos implementam 13 vagas.
- **Energia:** `NetStored / NetCap` é a proporção armazenada/capacidade, não potência instantânea.
- **Capacidade zero:** não há proteção explícita antes da divisão por `NetCap`.
- **Colisão de flags:** flags derivadas das coordenadas podem colidir com as de outro processador.
- **Detecção de travamento:** a comparação com zero pode confundir uma pausa momentânea com travamento real.
- **Ordem dos links:** a associação de fábricas e reconstrutores depende da sequência dos edifícios conectados.
- **IDs de conteúdo:** os deslocamentos `+0`, `+1`, `+2`, `+3` devem ser revalidados entre versões do jogo.

## 14. Referências

- [Mindustry Logic — documentação oficial](https://mindustrygame.github.io/wiki/logic/0-introduction/)
- [Mindustry Logic — variáveis e constantes](https://github.com/MindustryGame/wiki/blob/master/docs/logic/3-variables.md)
- [LUnitControl — referência das instruções de controle de unidades](https://mindustrygame.github.io/docs/mindustry/logic/LUnitControl.html)

## Créditos

**MadeBylorD — Version 1.3**

Documentação elaborada a partir do código mlog fornecido. Os comportamentos descritos como observados vêm do fluxo das instruções; interpretações e limitações foram identificadas como tais.
