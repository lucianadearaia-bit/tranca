# Configuração do Tranca

Passo a passo para colocar o app no ar. Leva uns 20 minutos e só precisa ser feito uma vez.

## 1. Firebase (banco de dados e senhas)

1. Acesse [console.firebase.google.com](https://console.firebase.google.com) com uma conta Google e clique em **Adicionar projeto**. Nome: `tranca` (ou similar). O Google Analytics pode ficar desligado.
2. **Login por senha**: menu **Authentication** > **Primeiros passos** > **E-mail/senha** > ativar > Salvar.
3. **Contas**: em **Authentication** > **Usuários** > **Adicionar usuário**, crie:
   - `leitura@tranca.app` com a senha de visualização;
   - `editora@tranca.app` com a senha de edição.

   Os e-mails não precisam existir. O app só pede a senha.
4. **Proteção contra excesso de cadastros**: em **Authentication** > **Configurações** > **Ações do usuário**, desmarque **Ativar criação (inscrição)**.
5. **Banco**: menu **Firestore Database** > **Criar banco de dados** > local `southamerica-east1 (São Paulo)` > **modo de produção**.
6. **Regras**: em **Firestore Database** > **Regras**, apague o conteúdo, cole o arquivo [`firebase/firestore.rules`](../firebase/firestore.rules) e clique em **Publicar**.
7. **App web**: em **Configurações do projeto** (engrenagem) > **Seus apps**, clique no ícone `</>`, dê o nome "Tranca" e registre. Copie o bloco `firebaseConfig`.
8. No `index.html`, troque a linha `const FIREBASE_CONFIG = null;` pelo bloco copiado, por exemplo:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "tranca.firebaseapp.com",
     projectId: "tranca",
     storageBucket: "...",
     messagingSenderId: "...",
     appId: "..."
   };
   ```

   Esses dados não são secretos. Quem protege os dados são as regras do passo 6.

## 2. GitHub (hospedagem)

1. Crie um repositório (por exemplo, `tranca`) e envie o conteúdo desta pasta.
2. Em **Settings** > **Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
3. Em 1 ou 2 minutos, o app fica disponível em `https://SEU-USUARIO.github.io/tranca/`.
4. No Firebase, em **Authentication** > **Configurações** > **Domínios autorizados**, adicione `SEU-USUARIO.github.io`.

## 3. Primeiro acesso

1. Abra o endereço do app e entre com a senha de edição.
2. Crie um **Novo jogo**, inclua os jogadores e lance pontos pela súmula ou direto.
3. Compartilhe o endereço e a senha de visualização com quem for acompanhar o ranking do dia.

## Uso no dia a dia

| Tarefa | Onde |
|---|---|
| Criar jogo | Jogos > Novo jogo |
| Incluir jogadores | Dados do jogo |
| Lançar súmula | Abrir o jogo > Nova súmula |
| Lançar ou corrigir pontos | Abrir o jogo > Lançar pontos |
| Folha em branco | Abrir o jogo > Folha em branco |
| Imprimir ou mandar no WhatsApp | Imprimir / Salvar imagem no ranking do dia |
| Backup | Gerenciar > Baixar backup |
| Trocar uma senha | Firebase > Authentication > Usuários > menu da conta > Redefinir senha |

## Testar sem Firebase

Com `FIREBASE_CONFIG = null`, o app abre em modo demonstração e guarda tudo só no navegador. Abra por um servidor, por exemplo:

```powershell
python -m http.server 8765
```

Depois acesse `http://127.0.0.1:8765/`.
