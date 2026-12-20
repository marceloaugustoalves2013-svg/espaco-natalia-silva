# Espaço Natália Silva — prévia de site com agendamento

Prévia construída em 2026-12-19 a partir dos achados públicos do Instagram
@espaco.nataliasilva (Natália Silva, Nail Designer & Mentora, Cachoeirinha-PE,
10.130 seguidores) e do perfil ligado @spa_bronzee_epilacaoeestetica
(bronzeamento só aos fins de semana, epilação na cera e clareamento).

## Arquivos

- `index.html` — versão autocontida (365 KB, fotos embutidas), pronta para publicar.
- `template.html` — fonte de edição com `{{foto}}` no lugar das imagens.
- `assets/` — fotos originais (hero, spa e uma por serviço).
- `vercel.json` — configuração mínima de hospedagem.

## O que tem no site

- Visual premium claro feminino: marfim, terracota, rosé profundo e dourado
  sólido, sem gradiente, halo, vidro fosco ou kicker em caixa-alta.
- 8 serviços com foto própria, preço e duração: Alongamento Molde Russo,
  Cutilagem Russa, Manutenção, Esmaltação em Gel, Bronzeamento (fim de
  semana), Epilação na Cera, Clareamento e Mentoria Nail Designer.
- Bronzeamento só libera sábado e domingo no agendamento.
- Agendamento dentro do site, sem WhatsApp: serviço → profissional
  (Natália Silva ou primeiro horário livre) → dia → horário → nome/telefone,
  com código de confirmação, bloqueio do horário e erro visível junto ao botão.
- Área da dona com PIN de demonstração **1234**: filtros por dia, profissional
  e status; confirmar, concluir, cancelar e bloquear horários.
- Seção de mentoria/cursos citando o curso já divulgado de Molde Russo +
  Cutilagem Russa (bônus Poly Gel, Molde F1 e certificado), sem usar o
  investimento antigo como preço atual.
- Contato geral pelo Instagram dela; nenhum telefone ou endereço inventado.

## Valores de exemplo (confirmar com a Natália)

Alongamento R$ 180 (120 min), Cutilagem Russa R$ 60 (50 min), Manutenção
R$ 110 (90 min), Esmaltação em Gel R$ 80 (60 min), Bronzeamento R$ 90
(60 min), Epilação na Cera R$ 70 (45 min), Clareamento R$ 100 (60 min),
Mentoria R$ 299 (180 min). Horários de agendamento 8h–18h também são de
exemplo. O rodapé do site avisa que preços, durações e horários são de
exemplo nesta prévia.

## Fotos

Versão v2 (2026-12-19): 10 fotos reais baixadas dos perfis públicos
@espaco.nataliasilva e @spa_bronzee_epilacaoeestetica — hero, seção de
bronze e uma por serviço (alongamento, cutilagem, manutenção, esmaltação,
bronzeamento, epilação, clareamento e mentoria/turma). Arquivos
`assets/*-real-v2.webp`, otimizados e embutidos no index.html.

## Teste feito (390 px, Chromium headless)

- 8 cards de serviço, 10 imagens, nenhuma quebrada, sem rolagem horizontal.
- Confirmar sem dia mostra o erro junto ao botão.
- Bronzeamento habilita só fins de semana; agendamento de sábado às 18h
  confirmou com código, caixa de sucesso dentro da tela e horário bloqueado.
- Área da dona abriu com PIN 1234, mostrou o agendamento como pendente,
  confirmou pelo painel e registrou bloqueio de horário.
- Detector Impeccable: 10 → 8 achados após corrigir contraste. Restantes são
  escolhas do briefing (fundo marfim, serifada editorial, faixa animada da
  série) e um falso positivo de contraste do detector no logo.

## Publicação (pendente)

O repositório `espaco-natalia-silva` **não existe** na conta
marceloaugustoalves2013-svg (busca retornou 0 e a leitura direta deu 404).
Para publicar: Marcelo cria o repositório público vazio com o nome exato
`espaco-natalia-silva`, seleciona no app do GitHub e avisa; aí sobe o
`index.html` + `vercel.json` e publica na Vercel.

Observação honesta: nesta demonstração os agendamentos ficam salvos no
aparelho de quem agenda. Para a Natália ver os agendamentos de qualquer
celular, o site real precisa de banco de dados.

## v3 parceria (2026-12-19)
Identidade real extraída do Instagram: parede marmorizada branco/cinza, preto,
dourado e monograma NS em script (logo recortada da foto do studio, só
aprimorada). Hero com vídeo real de unhas dela, seção do studio com foto real
e parallax, galeria de trabalhos reais, mentoria com foto da turma.
Link: https://espaco-natalia-silva.vercel.app?v=3

## v5 tabela real + localização (2026-12-20)
Natália enviou as tabelas: unhas (fibra R$ 110, alongamento em gel R$ 90,
manutenção R$ 70, banho em gel R$ 70/50, cutilagens, adicionais e
tradicional mão/pé), clareamento íntimo por área e combos (pagamento
antecipado garante o valor do combo), estética (sobrancelhas, facial e
corporal, remoção de sinais a consultar), epilação na cera completa com
combo e 10% de desconto nos procedimentos do mesmo dia, extensão de
cílios (Classic R$ 80 a Volume Russo R$ 140) e bronzeamento natural só
sábado e domingo por agendamento (valor a consultar). Catálogo por
categoria com filtro e agendamento de todos os 55 serviços dentro do
site, painel da dona PIN demo 1234. WhatsApp dela (87) 99156-4362 nos
contatos gerais e endereço Rua Santo Antônio de Pádua, em frente à
pracinha da Capela, Cachoeirinha-PE, com mapa do Google incorporado e
botão para abrir no Maps. Durações e horários seguem estimativas da
prévia. Fonte de edição: `template.html` + `build.py` gera o
`index.html` autocontido. Link: https://espaco-natalia-silva.vercel.app?v=5

## v6 localização corrigida (2026-12-20)
Botão "Abrir no Google Maps" aponta para o link exato enviado pela Natália:
https://maps.app.goo.gl/jUbfSMnfv8WY1Jwo7
Mapa incorporado busca "Espaço Natália Silva, Rua Santo Antônio de Pádua,
Cachoeirinha - PE". Link: https://espaco-natalia-silva.vercel.app?v=6

## v7 podologia (2026-12-20)
Natália também é podóloga clínica (@natalia_silva_podologa, 942 seguidores):
unha encravada/espícula, órtese ungueal, onicomicose com coleta para
laboratório, verruga plantar, calo com núcleo, desbaste plantar, profilaxia,
pé diabético, onicofose e home care, com atendimento em Cachoeirinha,
Salgueiro, Mirandiba e Serra Talhada. Valores não fixos, definidos após a
avaliação de cada caso: a Avaliação Podológica entra no catálogo e no
agendamento como "Após avaliação", sem preço na tela. Seção própria de
podologia com link para o perfil. O conector do Instagram não entregou
arquivo de foto dos posts de podologia, então a seção usa a foto real do
studio e a categoria usa a logo real, sem foto gerada. Link:
https://espaco-natalia-silva.vercel.app?v=7
