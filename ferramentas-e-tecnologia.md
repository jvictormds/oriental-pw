# Ferramentas e tecnologia

## Instalador próprio do client

**Problema:** o client era distribuído por Google Drive, OneDrive, Dropbox ou torrent. Para um jogador novo, isso depende de serviços de terceiros, com seus limites de download, logo no primeiro contato com o servidor.

**Solução em construção:** um instalador próprio. O jogador baixa um arquivo pequeno, e ele baixa o client com verificação de integridade, pausa e retomada.

**Decisão de infraestrutura:** hospedar os arquivos no Cloudflare, onde o domínio do servidor já está, em vez do servidor do jogo. Assim, o download de quem está chegando não disputa banda com quem está jogando.

## Agente de IA de atendimento

**Problema:** as mesmas dúvidas se repetem nos canais de atendimento, em dois idiomas, e dependem de alguém da equipe disponível.

**Solução planejada:** um agente de IA no WhatsApp, em português e inglês, construído no Cogfy Messenger.

| Escopo da v1 | O que faz |
|---|---|
| Dúvidas de jogo | Responde com base nos guias do site |
| Painel do Jogador | Ajuda com conta, acesso e funções do painel |
| Novos jogadores | Orienta da instalação ao primeiro login |
| Triagem | Encaminha para a equipe o que precisa de uma pessoa |

## Guias com IA

Os guias do site são atualizados com prompts no Lovable, e o conteúdo dos eventos é lido direto dos arquivos de dados do client com apoio do Claude. Isso reduz o tempo entre uma mudança no jogo e o guia atualizado.

## Aprendizado

As mesmas ferramentas que uso em produtos de saúde (Lovable, Cogfy, Claude) funcionam num projeto voluntário com equipe pequena. O ganho é o mesmo: resolver rápido, sem esperar um time de desenvolvimento.
