# HUB de KPI GPAR

Site estático (GitHub Pages) com a home do HUB e o painel **Gestão de relatos**.
Qualquer pessoa com o link vê os painéis. Só quem tem usuário e senha, pelo **cadeado** no canto superior direito, envia as planilhas novas.

## Uso local, sem GitHub (mais simples)

1. Descompacte a pasta no computador.
2. Dê dois cliques em `index.html` (abre no Chrome ou Edge).
3. Abra a caixa **Gestão de relatos** e solte as planilhas. O app identifica qual é qual.

Sem o arquivo `config.json`, o app roda em modo local: não há cadeado nem login, e os dados ficam salvos **no navegador deste computador**. Cada arquivo novo substitui o anterior do mesmo tipo.

Limites do modo local:
- Só quem usa esse computador, nesse navegador, vê os dados. Outra pessoa ou outro navegador precisa subir as planilhas de novo.
- Limpar os dados do navegador apaga os dados do painel. Basta subir as planilhas outra vez.
- Mantenha a pasta inteira junta (o logo `belgo-logo.svg` fica ao lado do `index.html`).
- Se precisar que outras pessoas da empresa vejam o mesmo painel, use um dos dois caminhos: GitHub Pages (abaixo) ou um servidor interno.

---

# Publicação no GitHub Pages

## Como funciona

1. Quem atualiza entra pelo cadeado e solta as planilhas (eventos×ações em Excel, ações em CSV, eventos com risco em CSV).
2. O navegador lê as planilhas e grava o resultado em `data/eventos.json`, `data/acoes.json` e `data/risco.json` neste repositório, usando a API do GitHub.
3. O GitHub Pages republica o site (cerca de 1 minuto) e todos passam a ver os dados novos.
4. Cada arquivo enviado **substitui** o anterior do mesmo tipo. Não há duplicatas.

O login é real: o token do GitHub fica criptografado em `config.json` (AES-256 com chave derivada de usuário + senha por PBKDF2, 600 mil iterações). Sem os dois, o token não é recuperável.

## Instalação (uma vez)

### 1. Criar o repositório
- No GitHub: **New repository**, nome sugerido `hub-kpi-gpar`.
- Envie todo o conteúdo desta pasta para a raiz do repositório (inclusive `.nojekyll` e a pasta `data/`).

### 2. Ativar o GitHub Pages
- **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, pasta `/ (root)`.
- O endereço fica `https://SEU-USUARIO.github.io/hub-kpi-gpar/`.

### 3. Criar o token de publicação
- GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
- *Repository access*: **Only select repositories** → este repositório.
- *Permissions → Repository permissions → Contents*: **Read and write**. Nenhuma outra.
- Escolha uma validade (máximo de 1 ano) e anote a data para renovar.

### 4. Gerar o config.json
- Abra `tools/gerar-config.html` no seu computador (duplo clique).
- Informe `dono/repositorio`, branch, o token, e escolha **usuário** e **senha de edição** (mínimo 12 caracteres) e o **usuário e senha de acesso ao site**.
- Baixe o `config.json` e coloque na **raiz** do repositório, ao lado do `index.html`.

Pronto. Abra o site, clique no cadeado, entre e envie as planilhas.

## Uso diário
1. Abra o site e clique no cadeado.
2. Entre com usuário e senha.
3. Solte as planilhas do dia (pode ser só uma delas). O app identifica qual é qual.
4. Aguarde a mensagem "Publicado". Em cerca de 1 minuto os outros usuários veem os dados novos. Atualize a página com F5 se não aparecer.

## Renovar o token
Quando o token expirar, o envio falha com a mensagem "O token do GitHub não é mais válido". Crie outro token (passo 3), gere um novo `config.json` (passo 4) e substitua o arquivo no repositório. Pode manter o mesmo usuário e senha.

## Trocar a senha
Gere um novo `config.json` com a senha nova e substitua o arquivo.

## Senha de acesso ao site
O `config.json` agora leva também um **usuário e senha de acesso** (campos "de acesso ao site" no gerador). Sem eles o site mostra só a tela de login. Os arquivos `data/*.json` são publicados **criptografados** (AES-256) com uma chave derivada dessa senha, então quem abrir o arquivo direto no GitHub vê só texto embaralhado. Maiúsculas e acentos no usuário são ignorados.

Depois de gerar o novo `config.json`, **envie as planilhas de novo**: é o envio que grava os dados já criptografados.

## Privacidade: leia antes de publicar
- GitHub Pages em conta gratuita publica o site e o repositório na internet aberta. A proteção acima vale tanto quanto a senha: **uma senha curta (como `123`) é descoberta em segundos** por quem baixar o `config.json` e os dados, e então todos os dados ficam legíveis. Para proteção real, use 12 caracteres ou mais.
- O texto do relato (narrativa) **não é publicado**. O campo "Relatado por" é publicado (criptografado) e aparece em todo o site.
- Se os dados são sensíveis, use GitHub Enterprise Cloud com Pages privado, ou um servidor da empresa com autenticação. A estrutura do app serve nos dois casos.
- A senha de edição (cadeado) precisa ser longa e única.

## Estrutura
```
index.html            home do HUB + painel de gestão de relatos
belgo-logo.svg        logo da marca (manual de marca Belgo Arames)
config.json           repositório e token criptografado (você gera)
data/                 eventos.json, acoes.json, risco.json (gerados pelo app)
tools/gerar-config.html   gerador do config.json (roda no seu computador)
.nojekyll             desliga o Jekyll no Pages
```

## Planilhas aceitas
- **1. Eventos e ações vinculadas (Excel):** coluna "ID do evento" e "Id" (ID da ação), usada para ligar relato e ação.
- **2. Ações (CSV ou Excel):** colunas "Id" e "Fontes".
- **3. Eventos com risco (CSV, opcional):** colunas "ID do evento" e "Título do evento"; traz risco ("Actual Gravidade") e local.
- Eventos com data anterior a 01/01/2025 são ignorados.
