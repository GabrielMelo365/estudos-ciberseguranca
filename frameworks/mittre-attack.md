# MITRE ATT&CK

## Varredura Ativa (Active Scanning, T1595)
**O que é:** Os adversários podem executar varreduras de reconhecimento ativo para coletar informações que podem ser usadas durante ataques.

**Subtécnicas:**
- **T1595.001, Scanning IP Blocks:** analisam os blocos de IP das vítimas para coletar informações que podem ser usadas em ataques ou ameaças, os atacantes também podem analisar blocos de IP para coletar informações sobre a rede de suas vítimas.
- **T1595.002, Vulnerability Scanning:** os atacantes analisam as vítimas em busca de vulnerabilidade que podem ser usadas em um ataque. As varreduras de vulnerabilidade normalmente verificam se a configuração de um host/aplicativo alvo está alinhada com o alvo explorado.
- **T1595.003, Wordlist Scanning:** o objetivo dos atacantes é a identificação de conteúdo e infraestrutura, eles utilizam técnicas de rastreamento e força bruta, 

**Diferença para o reconhecimento passivo:** aqui há contato direto com
o alvo, então deixa rastro nos logs.

**Como detectar:** muitas requisições vindas do mesmo IP, picos de
conexões em portas diferentes e acessos a caminhos que não existem, processos que utilizam a rede que não se comunicam com ela ou que nunca foram vistos antes e protocolos que não seguem padrão ou fluxo esperado de tráfego.

**O que eu aprendi:** Como os atacantes coletam as informações desejadas através da varredura e suas subtécnicas e as formas de detectar elas: **Varredura antiva (T1595):** Fluxos de dados incomum, pacotes estranhos que não pertencem a fluxos estabelecidos, padrões de tráfegos gratuitos ou anômalos e sintaxe ou estrutura anômalas
**T1595.001:** Tentativas de conexões repetidas e comportamento de varredura incomum 
**T1595.002:** Arquivos que normalmente não iniciam conexões para os respectivos protocolos e pacotes estranhos que não pertencem a fluxos estabelecidos
**T1595.003:** Varreduras em grandes quantidades originadas de uma única fonte podem ser um atacante ou botnet.

Varredura ativa, técnica T1595 - Empresarial | MITRE ATT&CK® https://share.google/nuDjpMFqibVVw9bjP