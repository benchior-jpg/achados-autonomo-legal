# Política de Privacidade — Achados Autônomo

Última atualização: 11 de dezembro de 2026

**Responsável:** Autonomos (GitHub: benchior-jpg) · **Contato:** https://github.com/benchior-jpg/achados-autonomo-legal/issues (abra uma issue)

## 1. O que é o serviço
O Achados Autônomo é uma ferramenta de uso próprio, executada localmente no computador do criador, que prepara vídeos curtos de recomendação de produtos (achados da Shopee) e os envia para a conta do próprio criador no TikTok e para um chat privado do Telegram. Não é um serviço aberto a terceiros e não possui cadastro de usuários.

## 2. Dados que tratamos
- **Token de acesso do TikTok (OAuth 2.0)** da conta do próprio criador, obtido pelo Login Kit com os escopos `user.info.basic`, `video.upload` e `video.publish`. Fica somente no computador do criador (`data/tiktok_tokens.json`), fora de qualquer repositório.
- **Chaves de API** de serviços que o criador contratou (Gemini, Groq, Telegram, TikTok), guardadas no arquivo local `.env`.
- **Dados de produtos** (título, preço, nota, link de afiliado, imagens) vindos de ofertas públicas da Shopee ou de planilha do próprio criador.
- **Registros operacionais** (status de cada vídeo, contadores) em banco SQLite local.

## 3. O que não fazemos
Não coletamos, lemos, raspamos nem armazenamos dados pessoais de outros usuários do TikTok. Não vendemos nem compartilhamos dados. Não usamos cookies de rastreamento nem anúncios. Não automatizamos curtidas, seguidores ou comentários.

## 4. Com quem os dados trafegam
Para funcionar, o conteúdo (textos de produto, roteiro e vídeo finalizado) é enviado aos serviços que o criador escolheu usar: TikTok (Content Posting API), Telegram (Bot API), Google (Gemini, voz sintética) e Groq (texto). Cada serviço trata os dados conforme a sua própria política de privacidade.

## 5. Transparência sobre IA e publicidade
Os vídeos podem usar apresentadora, rosto e voz **gerados por inteligência artificial**; todo post leva a marcação "Conteúdo gerado por IA" e, quando enviado ao TikTok, o campo de conteúdo gerado por IA. Os vídeos têm caráter publicitário (links de afiliado) e exibem `#publicidade`.

## 6. Retenção e exclusão
Os dados ficam no computador do criador até que ele os apague. Para revogar o acesso do app, remova-o em TikTok → Configurações e privacidade → Segurança e permissões → Apps e serviços, e apague o arquivo `data/tiktok_tokens.json`.

## 7. Direitos (LGPD)
Você pode pedir acesso, correção ou exclusão de dados pessoais que porventura tenhamos sobre você escrevendo para https://github.com/benchior-jpg/achados-autonomo-legal/issues (abra uma issue).

## 8. Mudanças
Alterações nesta política serão publicadas nesta página com nova data.
