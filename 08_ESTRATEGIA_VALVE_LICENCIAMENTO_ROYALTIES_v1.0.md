# REINO DIGITAL — Estratégia Comercial para Valve

**Versão:** 1.0  
**Data:** 01/10/2026  
**Status:** DOCUMENTO DE ESTRATÉGIA / NÃO CONTRATUAL

## 1. Objetivo

Definir uma estratégia realista para apresentar o REINO DIGITAL à Valve visando, nesta ordem de preferência:

1. **licenciamento estratégico com royalties**;
2. **desenvolvimento conjunto financiado pela Valve**, preservando a titularidade do núcleo de propriedade intelectual;
3. **aquisição da propriedade intelectual ou da empresa/projeto**, com pagamento fixo e, opcionalmente, componente contingente;
4. **investimento estratégico**, apenas se o projeto for constituído como startup e a Valve desejar participação societária.

A proposta inicial não deve ser formulada como “quero que a Valve compre uma ideia”. Deve ser formulada como uma **tecnologia/plataforma em desenvolvimento, acompanhada de especificação técnica, protótipo e ativos de propriedade intelectual**.

## 2. Por que Valve

A Valve mantém uma linha de hardware Steam e uma infraestrutura de desenvolvimento Steamworks. A documentação atual do Steamworks lista Steam Deck, Steam Controller e os produtos Steam Machine e Steam Frame, além de ferramentas para desenvolvedores. A Valve também mantém canais oficiais de suporte para desenvolvedores e documentação específica de hardware. Fonte: [Steam Hardware](https://partner.steamgames.com/doc/steamhardware) e [Contacting Valve / Steam](https://partner.steamgames.com/doc/help/contact). 

O encaixe estratégico do REINO está em quatro frentes:

- **hardware:** um dispositivo pode hospedar um Reino;
- **SteamOS/execução:** experiências podem rodar em um appliance baseado em Linux;
- **Steamworks:** distribuição, identidade, multiplayer, conquistas e serviços podem ser integrados futuramente;
- **networking:** o Reino cria uma camada persistente de presença e território que pode coexistir com Internet, LAN, P2P e rádio de baixa potência.

Importante: esse encaixe é uma análise estratégica, não evidência de que a Valve esteja procurando atualmente esse produto.

## 3. Audiência dentro da Valve

A apresentação deve ser dirigida a pessoas capazes de avaliar simultaneamente **plataforma + hardware + networking + modelo de produto**. O alvo funcional é:

### Primário

- liderança/produto de Steam Hardware;
- liderança de plataforma/SteamOS;
- engenharia ou arquitetura de networking/multiplayer;
- responsáveis por novas iniciativas de hardware e plataforma.

### Secundário

- Steamworks / developer ecosystem;
- engenharia de sistemas distribuídos;
- segurança de plataforma;
- estratégia de novas experiências de uso.

### Não é o alvo principal

Um produtor de um jogo específico. O REINO não é apresentado inicialmente como um título; é apresentado como uma **camada de plataforma**.

## 4. Pedido recomendado

### Pedido A — Preferencial: licença estratégica + PoC pago

Propor uma estrutura em duas etapas:

**Etapa 1 — Evaluation / PoC**

A Valve financia uma avaliação técnica de duração definida, com escopo fechado, métricas e marcos de aceite.

Entregáveis:

- Realm Host;
- RNP mínimo;
- identidade e capabilities;
- dois jogadores;
- descoberta local;
- demonstração de um nó LoRa de controle/presença;
- documentação técnica e testes.

**Etapa 2 — opção de licenciamento**

Se o PoC atingir os critérios, as partes negociam uma licença exclusiva limitada ao **campo de uso Steam/Valve**.

A estrutura pretendida:

- taxa de opção/licenciamento inicial;
- financiamento de integração;
- royalty recorrente;
- valor mínimo anual, quando comercialmente justificável;
- relatórios periódicos;
- direito razoável de auditoria;
- cláusula de reversão/terminação por não utilização, quando juridicamente viável;
- tratamento separado para melhorias criadas pela Valve.

### Pedido B — aquisição

Caso a Valve não queira licenciar, mas queira controlar integralmente a tecnologia:

- aquisição dos ativos/IP; ou
- aquisição da sociedade que detenha o IP.

Pode-se negociar pagamento inicial + earn-out. Royalty pós-aquisição só deve ser incluído se houver justificativa comercial clara.

### Pedido C — desenvolvimento conjunto

A Valve financia a construção de uma versão integrada ao ecossistema Steam. O usuário mantém a titularidade do núcleo de IP e concede à Valve uma licença definida pelo contrato.

### Pedido D — investimento

Somente utilizar essa via se houver empresa constituída e tese de escala independente. O pedido seria investimento estratégico, não “financiamento de uma ideia”.

## 5. Estrutura de royalties

A base da remuneração deve ser definida contratualmente. Evitar a expressão vaga “royalty sobre o produto”.

Definições sugeridas:

### Royalty sobre hardware

Percentual acordado sobre a receita líquida atribuível a dispositivos que implementem elementos licenciados do REINO.

### Royalty sobre software/serviço

Percentual sobre recebimentos líquidos atribuíveis ao recurso REINO/licenciado quando houver monetização direta.

### Royalty sobre licenciamento de terceiros

Se a Valve sublicenciar a tecnologia a parceiros de hardware ou software, prever remuneração específica.

### Receita líquida

Deve haver definição objetiva para deduções permitidas, impostos indiretos, devoluções, chargebacks e valores efetivamente recebidos. Evitar uma definição unilateral que permita reduzir artificialmente a base.

## 6. O que NÃO pedir na primeira reunião

Não pedir simultaneamente:

- preço de venda elevado;
- participação societária;
- royalty permanente sobre toda a Steam;
- exclusividade mundial e irrestrita;
- desenvolvimento integral financiado sem protótipo.

O primeiro objetivo é conseguir **avaliação técnica séria e acesso ao decisor correto**.

## 7. Formato da apresentação

### Primeiro contato

Documento não confidencial de **2 páginas** + pitch visual de até 10 slides.

Tempo de leitura pretendido: 3–5 minutos.

Conteúdo:

1. problema;
2. conceito;
3. diagrama;
4. protótipo atual;
5. diferencial;
6. oportunidade para a Valve;
7. pedido de reunião.

Não enviar inicialmente o protocolo criptográfico completo, detalhes secretos de implementação ou qualquer invenção ainda não avaliada para proteção.

### Reunião de avaliação

**20–30 minutos**:

- 5 minutos: problema e conceito;
- 5 minutos: demonstração;
- 5 minutos: arquitetura e segurança;
- 5 minutos: LoRa/território;
- 5–10 minutos: perguntas e próximo passo.

### Reunião técnica posterior

**45–60 minutos**, somente depois de existir interesse concreto e um regime adequado de confidencialidade/documentação.

## 8. Estratégia de acesso

A documentação pública da Valve/Steamworks oferece suporte para desenvolvedores, mas não apresenta um canal geral identificado como “envie uma ideia de produto para aquisição”. Portanto, o caminho preferencial é uma **introdução profissional**, por exemplo por advogado de propriedade intelectual, investidor, aceleradora, publisher, parceiro de hardware ou contato já existente no ecossistema.

O suporte Steamworks é apropriado para questões de desenvolvimento/publicação e deve ser tratado como canal de desenvolvedor, não como garantia de avaliação de uma proposta de aquisição de IP. Fonte oficial: [Steamworks Contact](https://partner.steamgames.com/doc/help/contact).

## 9. Sequência negocial recomendada

```text
PROPRIEDADE / AUTORIA
        ↓
PROTÓTIPO
        ↓
DOSSIÊ NÃO CONFIDENCIAL
        ↓
INTRODUÇÃO À VALVE
        ↓
REUNIÃO INICIAL
        ↓
INTERESSE TÉCNICO
        ↓
CONFIDENCIALIDADE / DUE DILIGENCE
        ↓
PoC PAGO
        ↓
TERM SHEET
        ↓
LICENÇA / JDA / AQUISIÇÃO
```

## 10. Princípio de negociação

Não vender “uma ideia abstrata”. Vender o conjunto de ativos:

**arquitetura + protocolo + protótipo + documentação + know-how + potenciais direitos de PI + demonstração de mercado.**

## 11. Resultado desejado da primeira conversa

O resultado mínimo desejado não é dinheiro.

É:

> **“A Valve aceita uma segunda conversa técnica com as pessoas certas.”**

Esse é o indicador inicial de progresso.

## 12. Observação jurídica

Este documento é uma estratégia comercial e não substitui aconselhamento jurídico. Antes de revelar material não público, celebrar opção, licença, cessão ou acordo de desenvolvimento, consultar profissional qualificado em propriedade intelectual e contratos de tecnologia.
