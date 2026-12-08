# Reservas — LGMB, ICB-USP

Sistema de reservas dos equipamentos do laboratório. Ele já vem com
**Fluxo Laminar PA420**, **Fluxo Laminar PA410**, **Termociclador
Applied** e **Termociclador Eppendorf** — mas a lista não está presa ao
código: quem administra adiciona, edita e exclui equipamento pela própria
tela, na aba **Admin**.

Tudo cabe em um arquivo (`index.html`) hospedado no **GitHub Pages**, com
login e dados no **Firebase**. Os dois são gratuitos: não há servidor para
manter nem mensalidade para pagar.

| Arquivo | O que é |
|---|---|
| `index.html` | O sistema inteiro. Sem framework, sem compilação. |
| `firestore.rules` | As regras de segurança do banco. **Precisam ser publicadas.** |
| `testes.js` | 151 testes de lógica. `node testes.js`, sem instalar nada. |
| `testes-tela.js` | 98 testes do que é desenhado. Precisa do Playwright. |
| `README.md` | Este arquivo. |
| `Guia_Manutencao.pdf` | Guia ilustrado para quem for cuidar do sistema. |

---

## Antes de qualquer coisa: publique as regras

Se você está assumindo um sistema que já existe, **confira isto primeiro**.

As versões anteriores destas instruções mandavam publicar, no Firestore:

```
match /{document=**} {
  allow read, write: if request.auth != null;
}
```

Parece seguro porque exige login, mas quer dizer *"qualquer pessoa logada
pode escrever qualquer coisa em qualquer lugar"*. Na prática, qualquer
pessoa do laboratório com o console do navegador aberto consegue apagar a
reserva de outra, se promover a administradora ou zerar o limite de horas
de todo mundo. Ninguém precisa ser mal-intencionado para isso dar errado:
basta um script colado de algum lugar.

O arquivo `firestore.rules` deste repositório tem as regras certas, com
comentários explicando cada uma. Publique assim:

1. <https://console.firebase.google.com> → seu projeto
2. **Firestore Database** → aba **Regras**
3. Apague tudo que estiver lá e cole o conteúdo de `firestore.rules`
4. **Publicar**

Confira que a lista `emailDeAdmin()`, no começo do arquivo, tem o e-mail
de quem administra o sistema — e que é **igual** à constante
`ADMIN_EMAILS` do `index.html`. Se as duas discordarem, o responsável
entra como usuário comum e não consegue se promover.

> Nunca use `allow read, write: if true`: isso dispensa até o login e
> abre o banco para a internet inteira.

---

## Quem pode entrar

O login é com conta Google, e qualquer pessoa do mundo tem uma. O sistema
trata isso assim:

- Quem tem e-mail **`@usp.br`** (ou um subdomínio, como `ib.usp.br`)
  entra direto.
- Qualquer outra pessoa cria o cadastro, cai numa tela de **"aguardando
  liberação"** e **não enxerga nada** — nem a agenda, nem a lista de
  usuários — até um administrador aprovar pela aba Admin.

É assim que colaborador de fora continua conseguindo acesso sem que o
sistema fique aberto para a internet inteira.

Para mudar os domínios liberados, altere nos **dois** lugares:
`DOMINIOS_LIBERADOS` no `index.html` e a função `dominioLiberado()` no
`firestore.rules`. Só a segunda vale de verdade; a primeira é para a tela
saber o que dizer à pessoa.

> **No dia em que você publicar esta versão**, quem já usava o sistema com
> e-mail de fora cai na fila de uma vez. A aba Admin mostra um botão
> *"Liberar de uma vez os N cadastros que já existiam"* — confira a lista
> e use uma vez só. Quem é da USP não é afetado.

---

## Como funciona

- O **GitHub Pages** entrega o `index.html` ao navegador. Toda a
  interface e a lógica estão nesse arquivo.
- O **Firebase Authentication** faz o login com conta Google.
- O **Firebase Firestore** guarda reservas, usuários, limites e o
  contador de usos.
- Mudar aparência ou regras do sistema = editar o `index.html`.
- Ver ou corrigir dados = console do Firebase.

O `index.html` roda no computador de cada usuário e pode ser alterado por
qualquer um que abra o console do navegador. **Só o `firestore.rules`
roda no servidor e vale de verdade.** É por isso que ele importa mais que
qualquer verificação da tela.

---

## Instalar nas contas do laboratório

Cerca de 40 minutos. Você precisa de uma **conta Google do laboratório** e
de uma **conta GitHub do laboratório**.

### 1. Criar o projeto no Firebase

1. <https://console.firebase.google.com>, logado na conta do laboratório
2. **Adicionar projeto** → nome do projeto: `lgmb-icb` → pode recusar
   o Google Analytics → **Criar projeto**
3. Dentro do projeto, clique no ícone **`</>`** (app da Web) → apelido
   `reservas-web` → **Registrar app**
4. Copie o bloco `firebaseConfig` que aparece

### 2. Ligar o login com Google

5. Menu lateral → **Authentication** → **Vamos começar**
6. Aba **Método de login** → **Google** → **Ativar** → escolher um e-mail
   de suporte → **Salvar**

### 3. Criar o banco e publicar as regras

7. Menu lateral → **Firestore Database** → **Criar banco de dados**
8. Local: **`southamerica-east1` (São Paulo)** — mantém os dados no Brasil
9. **Iniciar no modo de produção**
10. Aba **Regras** → apagar tudo → colar o `firestore.rules` → **Publicar**

> Nunca escolha o "modo de teste": ele vem com data de validade e, quando
> a data passa, o sistema inteiro para com erro de *permissions*.

### 4. Configurar o arquivo

11. Abra o `index.html` em um editor de texto (o Bloco de Notas serve)
12. Procure (Ctrl+F) por `FIREBASE_CONFIG` e troque os valores pelos que
    você copiou no passo 4
13. Logo acima, em `ADMIN_EMAILS`, deixe os e-mails de quem vai
    administrar — os mesmos de `emailDeAdmin()` no `firestore.rules`.
    Já vem com `thalitacamilo@usp.br`.

> Se você abrir o site e aparecer uma faixa vermelha dizendo que o sistema
> não foi ligado ao banco, é porque o passo 12 ficou pela metade: procure
> por `COLE_AQUI` no `index.html`. O sistema avisa de propósito, em vez de
> abrir e falhar depois com uma mensagem que não diz o que fazer.

### 5. Publicar no GitHub

14. Conta GitHub do laboratório (`lgmbicb`) → **New repository** → nome `reservas`
    → **Public** → **Create**
15. **Add file → Upload files** → arraste `index.html`, `firestore.rules`,
    `testes.js`, `testes-tela.js`, `README.md` e o guia em PDF →
    **Commit changes**
16. **Settings → Pages** → Branch **main**, pasta **/ (root)** → **Save**
17. Em dois ou três minutos o endereço aparece ali no topo

O `index.html` precisa ficar na **raiz** do repositório. Se você arrastar
a pasta em vez dos arquivos, ele fica dentro de um subdiretório e o site
não abre.

### 6. Autorizar o endereço no Firebase

18. Volte ao Firebase → **Authentication** → **Configurações** →
    **Domínios autorizados** → **Adicionar domínio**
19. Digite só o domínio, sem `https://` e sem o caminho:
    `nome-da-conta.github.io`

Pular este passo é o erro mais comum e o mais confuso: o login abre a
janela do Google, você escolhe a conta, e a tela volta para o começo sem
mensagem de erro nenhuma.

### 7. Primeiro acesso

20. Abra o site em uma aba anônima e entre com a conta do responsável
21. Quem está em `ADMIN_EMAILS` já entra como administrador
22. Divulgue o link para o pessoal do laboratório

### 8. Conferir que as regras estão valendo

Este passo é o que separa "parece funcionar" de "está protegido". Com
**outra conta**, que não seja a do responsável:

- [ ] entra e consegue fazer uma reserva própria
- [ ] **não** vê a aba **Admin**
- [ ] abrindo a reserva de outra pessoa, não consegue excluí-la
- [ ] não consegue marcar uma reserva como **Manutenção**

E com uma conta Google **que não seja `@usp.br`** (um Gmail pessoal serve):

- [ ] consegue criar o cadastro
- [ ] cai na tela de **aguardando liberação**
- [ ] **não** consegue ver nenhuma reserva
- [ ] depois de o administrador liberar pela aba Admin, passa a ver

Se qualquer um desses falhar, as regras não foram publicadas ou foram
publicadas pela metade. Volte ao passo 10.

---

## E os dados que já existem?

A migração mais simples é **começar o banco novo limpo** e guardar o
histórico em CSV:

1. No sistema antigo, entre como administrador e clique em **CSV** na aba
   Admin — o arquivo traz todas as reservas de todos os equipamentos
2. Guarde esse CSV no Drive do laboratório como histórico permanente
3. Peça que refaçam no sistema novo apenas as **reservas futuras**, que
   costumam ser poucas

Copiar os dados direto entre projetos Firebase é possível, mas exige
ferramentas de linha de comando e não compensa para este volume.

---

## Manutenção do dia a dia

Quase tudo se faz dentro do próprio site, na aba **Admin**, visível só
para administradores:

- aprovar ou recusar reservas que passaram do limite de horas
- ajustar o limite mensal de cada pessoa, nos equipamentos que tiverem cota
- promover administradores, editar ou revogar usuários
- zerar o contador de usos depois de uma manutenção do equipamento
- exportar o CSV — vale fazer todo mês, como cópia de segurança

O que exige editar o `index.html` (procure pelo nome com Ctrl+F):

| O quê | Onde |
|---|---|
| Adicionar ou renomear equipamentos | `const EQUIPMENTS` |
| Administradores permanentes | `const ADMIN_EMAILS` |
| Limite padrão de horas por mês | `const DEFAULT_LIMIT` |
| Aviso de reserva longa | `const MAX_DAYS` |
| Recusa de reserva absurdamente longa | `const MAX_DIAS_RESERVA` |
| Credenciais do banco | `const FIREBASE_CONFIG` |

> Ao acrescentar um equipamento em `EQUIPMENTS`, **nunca mude o `id` de um
> equipamento que já tem reservas** — elas sumiriam da agenda, porque é o
> `id` que liga a reserva ao equipamento.

### Sempre rode os testes antes de subir

```bash
node testes.js
```

São 131 testes e levam menos de um segundo. Não precisa instalar nada nem
ter internet. Se aparecer um ✗, **não suba o arquivo**: o site vai para o
ar com o defeito.

Eles não são decorativos. Para ver que funcionam, estrague alguma coisa de
propósito — troque o `if(newStart<bEnd&&newEnd>bStart)` de `checkConflict`
por `if(newStart<=bEnd&&newEnd>=bStart)` — e cinco testes falham na hora.

### E, se mexer na aparência, rode também os testes de tela

```bash
npm install playwright     # só na primeira vez
node testes-tela.js
```

São 71 testes que abrem um navegador de verdade e medem o que foi
desenhado: se a reserva está pintada nas horas certas, se o rótulo cabe na
célula, se a reserva pendente não ficou igual à confirmada, se nada vaza da
borda com fonte 25% maior, se o texto continua legível no modo escuro.

Vale a pena entender por que existem separados. Os defeitos mais caros
deste tipo de sistema não são erros de conta — são erros de desenho, e
nenhum teste de lógica os pega. No sistema do LBEA a reserva **pendente
ficou idêntica à confirmada por meses**, porque a regra de CSS dela tinha o
mesmo peso da regra geral e numa edição qualquer foi parar antes dela. A
lógica estava certa o tempo todo; a tela é que mentia. Só um teste que mede
a cor desenhada pega isso.

O `testes.js` roda em qualquer máquina com Node e sem instalar nada, o que
importa para quem assumir o sistema. O `testes-tela.js` precisa de
navegador, e é opcional se você só mexeu em texto.

---

## O que mudou na entrega ao LGMB (dezembro de 2026)

**O catálogo de equipamentos saiu do código**

- O **Varioskan Lux** não faz mais parte do sistema.
- A aba **Admin** ganhou o cartão **Equipamentos**, onde quem administra
  adiciona, edita e exclui aparelho sem abrir o `index.html`. Dá para
  mudar nome, nome curto, cor na agenda, ordem na lista e o texto de
  regras que aparece no alto da agenda.
- Excluir um equipamento **não apaga as reservas dele**. O sistema avisa
  quantas existem e quantas ainda estão por vir antes de confirmar, e as
  reservas passam a aparecer como *"Equipamento removido"* — não são
  atribuídas ao primeiro aparelho da lista, que seria pior do que não
  mostrar nada, porque pareceria certo.
- O **limite mensal de horas** virou opção por equipamento e nasce
  desligada em todos. Era um comportamento preso ao Varioskan.

**Reação overnight nos termocicladores**

- O formulário de reserva ganhou a opção **"Deixar reação rodando a noite
  toda"**, que aparece só nos aparelhos marcados para isso — os dois
  termocicladores, de partida.
- Marcando, a reserva vai sozinha até a hora em que o aparelho fica livre
  na manhã seguinte (09:00 de partida, ajustável por equipamento). Os
  campos de fim ficam travados enquanto a opção está marcada, para não
  desfazerem em silêncio o que ela prometeu.

**Controle de luz**

- Ficou só **"Luz da sala desligada durante o experimento"**.
- O campo **"Luz UV desligada após o uso"**, que aparecia nos fluxos, foi
  removido — do formulário, da lista de reservas, da planilha exportada e
  do texto de regras.

**Correções que vieram junto**

- O sistema agora **avisa na tela** quando o banco recusa uma leitura, em
  vez de só escrever no console. Antes, uma recusa de permissão deixava a
  agenda vazia e a tela inteira funcionando — e agenda vazia e agenda que
  não carregou são a mesma imagem para quem está olhando. Isso aconteceu
  no sistema do LBEA em 08/12/2026 e custou uma manhã.
- O `liberado()` das regras não aceitava `isAdmin`, enquanto a tela
  aceitava. Um administrador de fora do domínio `usp.br` entrava na tela
  e era recusado pelo servidor.
- A caixa de marcar dos campos de luz esticava pela linha inteira e
  empurrava o rótulo para longe dela.
- A duração escrita no formulário não acompanhava mudanças feitas por
  código, e saía com espaço duplo quando a reserva não passava de um dia.

---

## O que mudou nesta revisão (dezembro de 2026)

**Agenda: reservar um dia e meio de uma vez**

- O arrasto na grade de horas **atravessa a meia-noite**. Antes ele era
  abortado quando o ponteiro saía do dia em que tinha começado, e uma
  reserva de um dia e meio exigia marcar o dia inteiro, salvar, e marcar a
  metade do dia seguinte em outra reserva. Agora é só arrastar de segunda
  às 08h até terça às 20h, de uma vez.
- Durante o arrasto, as horas que já têm reserva aparecem **em vermelho**
  dentro da seleção. Dá para ver antes de soltar o botão que aquele trecho
  não vai passar, em vez de descobrir no erro ao salvar.
- Clicar na célula das **23h** abria o formulário com fim às 00:00 do
  *mesmo* dia, e salvar recusava com "fim deve ser após o início" — logo
  depois de a pessoa ter clicado numa célula livre. A hora seguinte às 23h
  agora é 00h do dia seguinte, como sempre deveria ter sido.
- Uma reserva que atravessa a meia-noite agora é desenhada como **uma
  faixa contínua**, e o rótulo de cada coluna diz o horário daquele dia:
  "08h →" na segunda, "→ 20h" na terça. Antes a segunda dizia "08–00h",
  que sugeria que a reserva acabava à meia-noite.

**Agenda: visão geral da semana**

- A aba Agenda ganhou um alternador com duas visões. **Horas · um
  equipamento** é a grade de sempre, para marcar horário. **Semana ·
  todos** põe os cinco equipamentos em linha e os sete dias em coluna,
  para ver de relance o que está ocupado sem trocar de equipamento cinco
  vezes. É a mesma visão que o sistema do LBEA usa mais.
- Clicar no nome do equipamento na visão geral abre a grade de horas dele.
  Clicar numa célula vazia abre uma reserva já naquele dia e naquele
  equipamento.
- Em celular a célula vira um ponto com o número de reservas do dia, em
  vez de um nome cortado no meio — "Dan…" não identifica ninguém.

**Aparência**

- A cor da reserva deixou de ser um bloco posicionado em pixels sobre a
  grade e passou a tingir cada célula. Some de uma vez o desalinho quando
  a linha muda de altura (fonte maior, tela estreita), a sobreposição de
  duas reservas no mesmo horário, e a constante `28px` repetida no CSS e
  no JavaScript.
- Reserva **aguardando aprovação** agora é hachurada, não só avermelhada.
- O cabeçalho e a coluna das horas ficam **fixos** ao rolar.
- Fim de semana sombreado e marca da hora atual na coluna de hoje.
- **Modo escuro:** o texto roxo sobre fundo roxo-claro estava quase
  invisível — o cabeçalho do dia de hoje, o quadro de regras, os selos.
  Era um defeito antigo, de antes desta revisão. A cor de texto virou um
  token próprio, que clareia no escuro.

**Segurança**

- As regras do Firestore que este README mandava publicar deixavam
  qualquer pessoa logada apagar reserva alheia ou se promover a
  administradora. Agora há um `firestore.rules` de verdade.
- Os campos **laboratório** e **observações** são texto livre e apareciam
  sem tratamento em doze lugares da tela. Um laboratório chamado
  `<img src=x onerror=...>` executava código no navegador de todo mundo
  que abrisse a agenda. Todos os doze pontos foram corrigidos.
- As mensagens de erro do Firebase iam cruas para a tela, em inglês e sem
  tratamento. Agora são traduzidas, inclusive o caso de abrir o sistema
  por dentro do WhatsApp, que é o mais comum.

**Contas erradas**

- As horas do mês nunca voltavam ao cancelar ou encurtar uma reserva: o
  total só subia. O número agora é somado das próprias reservas, então
  cancelar devolve as horas sozinho. Também não há mais como duas pessoas
  reservando ao mesmo tempo perderem a conta uma da outra.
- Uma reserva que terminasse às 00:00 bloqueava o **dia de fim inteiro**
  para os outros, porque `0` é "falso" em JavaScript e virava 24h.
- Reservas que atravessam a virada do mês agora dividem as horas entre os
  dois meses, em vez de jogar tudo no mês em que foram criadas.
- Duas interpolações apareciam escritas na tela do administrador, como
  texto: `${DEFAULT_LIMIT}h/mês` e o nome do mês.

**Privacidade dos usuários**

- Qualquer pessoa com conta Google podia se cadastrar e ver a agenda
  inteira: nomes, e-mails, laboratórios, amostras e o horário em que cada
  pessoa está no prédio. Agora só `@usp.br` entra direto; o resto passa
  pela fila de liberação.
- O **primeiro usuário a entrar virava administrador**. Numa instalação
  nova, bastava divulgar o link antes de o responsável fazer o primeiro
  acesso. Agora só a lista `ADMIN_EMAILS` concede essa permissão.
- O **campo de telefone saiu** das reservas. Era o dado mais pessoal que
  o sistema guardava. A aba Admin tem um botão para apagar os telefones
  que já estavam gravados.
- A tela de cadastro agora **diz o que o sistema guarda** e quem vê.
- O site não é mais indexável por buscadores.
- Apagar a **reserva de outra pessoa** deixa registro de quem apagou, e a
  confirmação avisa que a pessoa não será notificada automaticamente.
- A aba Admin ganhou **arquivamento**: baixa o CSV das reservas antigas e
  as apaga do banco. Guardar para sempre quem usou o quê, com que amostra
  e a que horas não ajuda ninguém e aumenta o estrago de qualquer
  vazamento.

**Robustez**

- Uma data de fim com o ano errado criava uma reserva de décadas que
  ocupava o equipamento para sempre. Agora o sistema recusa acima de
  `MAX_DIAS_RESERVA` dias.
- A agenda registrava um novo ouvinte de evento a cada redesenho, e ela se
  redesenha a cada mudança no banco. Agora registra uma vez só.
- A agenda varria todas as reservas de todos os tempos, 24 vezes por dia
  da semana. Agora recorta antes a semana visível.
- Os campos de hora do formulário só eram preenchidos no fim da
  inicialização. Aberto antes disso, o formulário vinha com a hora em
  branco — atribuir valor a um `<select>` vazio não faz nada, e não
  reclama. Agora quem precisa das opções as pede.
- O sistema não tinha nenhum teste. Agora tem **131 de lógica e 71 de
  tela**.

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| Site mostra a versão antiga depois de atualizar | Cache do navegador. Teste em aba anônima. |
| *Missing or insufficient permissions* | As regras não foram publicadas, ou expiraram por estarem em "modo de teste". Republique o `firestore.rules`. |
| *Unable to process request due to missing initial state* | Abriram o link por dentro do WhatsApp. O próprio sistema explica na tela: três pontinhos → "Abrir no navegador". |
| *auth/api-key-not-valid* | O `FIREBASE_CONFIG` não bate com o projeto. Refaça os passos 4 e 12. |
| *auth/unauthorized-domain* | Falta autorizar o domínio. Refaça o passo 19. |
| Login abre e volta para a tela inicial, sem erro | O mesmo: falta autorizar o domínio. |
| *operation-not-supported-in-this-environment* | Abriram o arquivo com dois cliques. O login só funciona pelo endereço do site. |
| Botão travado em "Salvando..." | A conexão caiu; o sistema libera sozinho em cerca de 10 segundos. |
| Uma reserva "sumiu" | Confira o filtro da aba Reservas, se está pendente e se é do equipamento certo. |

---

## Trocando o responsável

1. **Firebase**: engrenagem → Usuários e permissões → adicionar o e-mail
   da pessoa como **Proprietário**
2. **GitHub**: Settings → Collaborators → adicionar a conta dela
3. **Código**: incluir o e-mail em `ADMIN_EMAILS` no `index.html` **e** em
   `emailDeAdmin()` no `firestore.rules`; subir os dois
4. **Entregar**: este README, o guia em PDF e um CSV de backup recente

---

*Sistema de reservas do LGMB — ICB-USP.
Instalação original e revisão de dezembro de 2026: Danilo Pavão (LBEA).*
