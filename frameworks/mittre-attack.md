# MITRE ATT&CK

## Varredura Ativa (Active Scanning, T1595)
**O que é:** Os adversários podem executar varreduras de reconhecimento ativo para coletar informações que podem ser usadas durante ataques.

**Subtécnicas:**
- **T1595.001, Scanning IP Blocks:** varre faixas de IP do alvo para
  descobrir quais endereços estão ativos.
- **T1595.002, Vulnerability Scanning:** procura versões e falhas
  conhecidas nos serviços encontrados.
- **T1595.003, Wordlist Scanning:** testa listas de palavras para achar
  diretórios, arquivos, subdomínios ou páginas escondidas.

**Diferença para o reconhecimento passivo:** aqui há contato direto com
o alvo, então deixa rastro nos logs.

**Como detectar:** muitas requisições vindas do mesmo IP, picos de
conexões em portas diferentes e acessos a caminhos que não existem, processos que utilizam a rede que não se comunicam com ela ou que nunca foram vistos antes e protocolos que não segue padrão ou fluxo esperado de tráfego.

**O que eu aprendi:** Como os atacantes coletam as informações desejadas através da varredura e suas subtécnicas e a forma de detectar cada uma delas para se prevenir