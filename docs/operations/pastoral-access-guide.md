# Caixa Pastoral: atendimento pelo e-mail

Este guia é para entregar à equipe técnica e aos pastores da igreja. Desde 11/12/2026, **todo o atendimento de triagens e mensagens do site é feito pelo Gmail da igreja**: não é preciso instalar nada nem aprender programa novo.

## Como atender (para os pastores)

1. Quando alguém envia a triagem ou o Fale Conosco, chega um e-mail no Gmail da igreja:
    - **`[Triagem] Nome — Programa (PLM-…)`** para pedidos de ajuda;
    - **`[Contato] Assunto — Nome (CTT-…)`** para mensagens gerais (por exemplo, compra de livros).
2. Abra o e-mail. Os dados aparecem em letra grande: nome, como a pessoa prefere ser contatada, telefone, e-mail, programa e o relato ou a mensagem num quadro destacado.
3. Responda do jeito que a pessoa preferiu:
    - **E-mail:** clique em **Responder** no Gmail. A resposta vai direto para a pessoa, não para o site.
    - **WhatsApp:** toque no botão **Abrir conversa no WhatsApp**.
    - **Ligação:** toque no botão **Ligar para…** (no celular, já abre a chamada).
4. Pronto. Não há mais nada a fazer no site.

!!! warning "Cuidados com o Gmail da igreja"
    - Os e-mails de triagem contêm relatos confidenciais. **Não encaminhe** e não copie para outros lugares.
    - Ative a **verificação em duas etapas** no Gmail da igreja: a senha passa a proteger dados sensíveis.
    - Depois de concluir um atendimento, **apague o e-mail** da triagem (e esvazie a lixeira). A política de privacidade promete guardar a cópia só enquanto for necessária.

### Organizar o Gmail (opcional, 2 minutos, uma vez só)

Para as triagens ficarem separadas numa pasta própria:

1. No Gmail (computador), digite na busca: `subject:"[Triagem]"` e tecle Enter.
2. Clique no ícone de opções da busca (à direita da caixa de busca) → **Criar filtro**.
3. Marque **Aplicar o marcador** → **Novo marcador** → `Triagens` → **Criar filtro**.
4. Repita com `subject:"[Contato]"` e o marcador `Contatos`.

O mesmo assunto padronizado também facilita a busca, inclusive por um assistente de IA, se a igreja decidir usar um.

## Reserva: acesso direto ao banco (para técnicos)

O banco continua guardando tudo cifrado e apaga sozinho em 180 dias. As partes A e B abaixo só são necessárias se um e-mail se perder ou para auditoria; **os pastores não precisam delas**.

!!! danger "Regras que valem para todos"
    - **Cada pessoa tem o próprio acesso.** Nunca compartilhe usuário ou senha. Toda leitura fica registrada no nome de quem leu.
    - **Senhas e chaves nunca vão para WhatsApp, e-mail, issue, print ou documento.** Entregue pessoalmente ou por um cofre de senhas.
    - Use só um **computador de confiança**, com senha de acesso e antivírus em dia. Não use computador público ou emprestado.
    - Não copie o conteúdo das triagens para arquivos, planilhas ou mensagens.

## Quem faz o quê

| Papel | Quem | O que faz |
|---|---|---|
| Técnico responsável | Quem tem a senha dona do banco (Neon) | Cria, ativa, altera e remove os acessos (parte A) |
| Pastor ou operador | Pastor Airton, Paulo Gouvêa e quem mais for autorizado | Lê as triagens e, se autorizado, atualiza o andamento (parte B) |

Situação atual dos acessos:

| Pessoa | Usuário | Pode ler | Pode mudar o andamento | Login |
|---|---|---|---|---|
| Paulo Gouvêa | `pastoral_paulo_gouvea` | Sim | Não | Ativo |
| Pastor Airton | `pastoral_airton` | Sim | Sim | Ativo (desde 11/12/2026) |

## Parte A: para o técnico responsável

Todos os comandos abaixo rodam no **SQL Editor** do projeto de produção no painel do Neon, conectado como dona do banco. Depois de usar uma senha no editor, **apague essa entrada do histórico** do editor.

### A1. Ativar o login do Pastor Airton

Faça isso **presencialmente, junto com ele**, para que ele mesmo escolha a senha.

1. Peça ao Airton que digite a senha escolhida diretamente no editor, no lugar de `SENHA_DO_AIRTON`:

    ```sql
    ALTER ROLE pastoral_airton LOGIN PASSWORD 'SENHA_DO_AIRTON';
    ```

2. Apague a entrada do histórico do SQL Editor.
3. Siga a parte B no computador dele.

### A2. Permitir que alguém mude o andamento (ou retirar)

Só leitura é o padrão. Para permitir também mudar o andamento (`set-status`):

```sql
GRANT plm_pastoral_editor TO pastoral_paulo_gouvea;
```

Para voltar a só leitura:

```sql
REVOKE plm_pastoral_editor FROM pastoral_paulo_gouvea;
```

Troque o nome do usuário conforme a pessoa (por exemplo, `pastoral_airton`).

### A3. Dar acesso a uma pessoa nova

Um usuário por pessoa, com nome rastreável (`pastoral_` + nome, sem acento e sem espaço). A pessoa digita a própria senha:

```sql
-- só leitura
CREATE ROLE pastoral_nome LOGIN PASSWORD 'SENHA_DA_PESSOA' IN ROLE plm_pastoral;
```

Para que ela também mude o andamento, rode o `GRANT` da seção A2. Depois, siga a parte B no computador dela.

### A4. Retirar o acesso de quem saiu

```sql
DROP OWNED BY pastoral_nome;
DROP ROLE pastoral_nome;
```

O histórico de leituras continua guardado com o nome da pessoa. Se ela tinha a chave `TRIAGE_KEY_V1` no computador, peça que a apague. Se houver suspeita de vazamento da chave, avise a coordenação.

### A5. Conferir quem tem acesso

```sql
SELECT r.rolname AS usuario,
       r.rolcanlogin AS login_ativo,
       pg_has_role(r.rolname, 'plm_pastoral_editor', 'MEMBER') AS muda_andamento
FROM pg_roles r
WHERE r.rolname LIKE 'pastoral\_%'
ORDER BY 1;
```

## Parte B: para o pastor ou operador (no computador dele)

Feito uma vez, com o técnico ao lado.

### B1. Preparar o computador

1. Instale o **Node.js 22** (versão LTS, de nodejs.org) e o **Git**.
2. Abra o **PowerShell** e baixe o projeto:

    ```powershell
    git clone https://github.com/purelifeministriesbrasil/backend.git
    cd backend
    corepack enable
    pnpm install --frozen-lockfile
    ```

    O repositório é privado: a pessoa precisa de acesso de leitura no GitHub, ou o técnico copia a pasta para o computador dela.

### B2. Configurar as credenciais

Crie, **dentro da pasta `backend`**, um arquivo chamado `.env.pastoral` com duas linhas. O técnico fornece os valores pessoalmente:

```text
PASTORAL_DATABASE_URL=postgresql://pastoral_nome:SENHA@HOST-DO-NEON/neondb?sslmode=require
TRIAGE_KEY_V1=CHAVE_FORNECIDA_PELO_TÉCNICO
```

- `PASTORAL_DATABASE_URL` usa a **conexão direta** do Neon (sem `-pooler` no endereço), com o usuário e a senha **da própria pessoa**.
- `TRIAGE_KEY_V1` é a chave que decifra as triagens. Ela é a mesma para todos e é o dado mais sensível do sistema.
- Esse arquivo **nunca** sai desse computador e **nunca** vai para o Git (os arquivos `.env*` já são ignorados).

### B3. Usar no dia a dia

Sempre dentro da pasta `backend`, no PowerShell:

| Para | Comando |
|---|---|
| Ver o que está pendente | `node --env-file=.env.pastoral scripts/pastoral-inbox.mjs list` |
| Ler o contato de uma triagem | `node --env-file=.env.pastoral scripts/pastoral-inbox.mjs show CÓDIGO --reason "motivo da leitura"` |
| Ler também o relato | Acrescente `--include-report` ao comando acima |
| Mudar o andamento (se autorizado) | `node --env-file=.env.pastoral scripts/pastoral-inbox.mjs set-status CÓDIGO in_review --reason "motivo"` |

- O `CÓDIGO` aparece na lista. O motivo é obrigatório (mínimo de 5 caracteres) e fica registrado.
- Andamentos possíveis: triagem `received`, `in_review`, `contacted`, `closed`; contato `received`, `answered`, `closed`.
- Feche o PowerShell ao terminar. Não salve a saída em arquivo.

### B4. Problemas comuns

| Mensagem | O que fazer |
|---|---|
| `PASTORAL_DATABASE_URL não definido` | Rode o comando dentro da pasta `backend` e confira o nome do arquivo `.env.pastoral` |
| Erro de senha ou `password authentication failed` | O login pode estar desativado ou a senha errada: chame o técnico (A1) |
| `Chave TRIAGE_KEY_V1 ausente ou inválida` | Confira a linha da chave no `.env.pastoral`, sem espaços nem aspas |
| Recusa ao mudar o andamento | A pessoa só tem leitura: o técnico decide se aplica a seção A2 |

## Referências técnicas

- [CLI Cheatsheet, Caixa pastoral](cli-cheatsheet.md#caixa-pastoral)
- [Runbook de roles do banco](https://github.com/purelifeministriesbrasil/backend/blob/main/docs/runbooks/db-roles.md), seções 5 e 6
