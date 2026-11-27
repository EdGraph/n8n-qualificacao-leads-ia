# Qualificação automática de leads com n8n e IA

Automação que classifica leads com IA, registra tudo no Google Sheets e avisa o vendedor quando chega um contato quente.

<img width="972" height="684" alt="Screenshot 2026-11-27 at 10 27 03" src="https://github.com/user-attachments/assets/89489ee5-49ed-4afe-9325-5ab2fabf1774" />


## O problema
O vendedor demora para responder os leads interessados e perde tempo com contatos vagos.

## A solução
Cada contato do formulário é triado, classificado por IA e registrado. Leads quentes geram aviso imediato ao vendedor, e mensagens vagas recebem uma resposta automática pedindo mais detalhes.

## Como funciona
1. A automação começa quando um lead preenche o formulário de contato.
2. O fluxo verifica se a mensagem do lead é muito curta.
3. Se for curta, as informações do lead são registradas no Google Sheets com o status "Aguardando mais informações".
4. Em seguida, o lead recebe um e-mail automático pedindo mais detalhes sobre o que precisa automatizar.
5. Se a mensagem não for curta, a IA (Gemini) analisa a mensagem e classifica o lead como Quente, Morno ou Frio.
6. As informações do lead são registradas no Google Sheets com o status "Classificado".
7. Se o lead for classificado como Quente, o vendedor recebe um aviso por e-mail.

## Tratamento de casos especiais
- O formulário exige nome, e-mail e mensagem, evitando leads incompletos.
- Mensagens muito curtas (como "Quanto custa?") não vão para a IA, porque são vagas demais para classificar.
- A resposta da IA é padronizada (sem espaços e em minúsculas) antes da comparação, para que "QUENTE" e "Quente" sejam tratados da mesma forma.
- O horário de cada registro é salvo no fuso de São Paulo.

## Ferramentas
- n8n
- Google Gemini
- Google Sheets
- Gmail

## Vídeo de demonstração
[Assista no YouTube](https://www.youtube.com/watch?v=M2fOLi-DZ2I)

## Como usar
1. Importe o arquivo `fluxo.json` no n8n (menu ⋯ → Import from File).
2. Crie as credenciais do Google Sheets, do Gmail e do Google Gemini no n8n.
3. Crie uma planilha com as colunas: data, nome, email, empresa, mensagem, classificacao e status.
4. Nos nós do Google Sheets, selecione a sua planilha.
5. No nó "Avisar vendedor por e-mail", troque o e-mail pelo do vendedor.
6. Ative o fluxo e compartilhe o link do formulário.

## O que aprendi
Neste projeto, aprendi a pensar nos casos que podem dar errado, e não só no caminho em que tudo funciona. Por exemplo: e se a IA responder "QUENTE" em vez de "Quente"? Para evitar falhas, padronizei a resposta antes de compará-la. Também aprendi a tomar decisões sobre o fluxo, como não enviar mensagens muito curtas para a IA, já que não daria para classificá-las bem. Por fim, aprendi a conectar o n8n ao Gmail para avisar o vendedor e responder o lead automaticamente.
