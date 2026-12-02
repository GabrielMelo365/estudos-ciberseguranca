# MITRE ATT&CK

## Varredura Ativa (Active Scanning, T1595)
**O que é:** Os adversários podem executar varreduras de reconhecimento ativo para coletar informações que podem ser usadas durante ataques.

**Subtécnicas:**
- **T1595.001, Scanning IP Blocks:** Os  atacantes analisam o bloco de IP da vítima para coletar informações sobre a rede e ver quais endereços estão ativos 
- **T1595.002, Vulnerability Scanning:** As varreduras de vulnerabilidade coletam software em execução e os números de versão por meio de banners de servidor, os atacantes utilizam esses dados para busca de serviços vulneráveis 
- **T1595.003, Wordlist Scanning:** Os atacantes criam listas dd palavras personalizadas e específicas para cada alvo usando os dados coletados e utilizam rastreamento ou força bruta para entrar em páginas antigas ou portas.

**Diferença para o reconhecimento passivo:** aqui há contato direto com
o alvo, então deixa rastro nos logs.

**Como detectar:** muitas requisições vindas do mesmo IP, picos de
conexões em portas diferentes e acessos a caminhos que não existem, processos que utilizam a rede que não se comunicam com ela ou que nunca foram vistos antes e protocolos que não seguem padrão ou fluxo esperado de tráfego.

**O que eu aprendi:** Como os atacantes coletam as informações desejadas através da varredura e suas subtécnicas e as formas de detectar elas: **Varredura antiva (T1595):** Fluxos de dados incomum, pacotes estranhos que não pertencem a fluxos estabelecidos, padrões de tráfegos sem necessidade ou anômalos.
**T1595.001:** Tentativas de conexões repetidas e comportamento de varredura incomum 
**T1595.002:** Arquivos que normalmente não iniciam conexões para os respectivos protocolos e pacotes estranhos que não pertencem a fluxos estabelecidos
**T1595.003:** Varreduras em grandes quantidades originadas de uma única fonte podem ser um atacante ou botnet.

Varredura ativa, técnica T1595 - Empresarial | MITRE ATT&CK® https://share.google/nuDjpMFqibVVw9bjP