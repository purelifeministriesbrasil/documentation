# Custódia e Descarte do Backup Legado do WordPress

!!! abstract "Resumo"
    Procedimento verificável para descartar com segurança o backup do WordPress antigo, e modelo do termo de descarte. Escrito em 29/11/2026 para a issue #30 (P8-LGPD-003). **Nada foi descartado ainda** e **o conteúdo do backup nunca foi aberto** para escrever este documento: ele pode conter dados pessoais e credenciais. A execução do descarte é **ação humana**, irreversível, e cabe ao responsável indicado abaixo.

!!! danger "Regras para quem executa"
    - **Não abra, copie, envie ou descreva o conteúdo** do backup (nem em issue, PR, chat, log ou captura de tela).
    - Registre só **metadados**: nomes de arquivo, tamanhos, datas, hashes e o que foi feito. Nunca registre trechos de conteúdo, e-mails, senhas ou nomes de pessoas.
    - Antes de apagar, confirme que **não há obrigação de guarda** (item 2 abaixo). Depois de apagado, **não há como recuperar**.

## 1. Situação conhecida

| Fato | Fonte |
|---|---|
| O backup foi recebido da agência que mantinha o site WordPress (Salient/WPBakery) e está na estação de trabalho do mantenedor, em uma pasta de backup do legado, **fora de qualquer repositório** | [Migração do Site Antigo](legacy-migration.md); auditoria de 22/11/2026 (evidência EV-086) |
| A auditoria o identificou por nomes e tamanhos: um arquivo de banco compactado (`.gz`, ≈ 6,6 MB) e 7 arquivos `.zip`, datados de 17/10/2026; **não foi aberto** | Auditoria (P8-LGPD-003) |
| O banco do WordPress contém dados pessoais (clientes da loja, pedidos, doações, inscritos, usuários) | [Migração do Site Antigo](legacy-migration.md#2-dados-pessoais-do-site-antigo) |
| Por decisão da diretoria, **nenhum desses dados foi importado** para o ecossistema novo | idem |
| Os checklists dizem que o backup recebido deve ser descartado após a virada (21/11/2026) | [Checklist de Go-live](go-live-checklist.md), `deployment.md` |
| Decisão registrada em 29/11/2026 (coordenação, em conversa com a engenharia): **descarte seguro**, sem retenção | Esta página |
| Responsável indicado em 04/12/2026 pela coordenação: **Tiago** (custódia e execução do descarte) | Resposta da coordenação no chat da sessão (04/12/2026) |
| Pastor informou em 04/12/2026 que **não há obrigação de guarda** dos dados do site antigo | Resposta da coordenação no chat da sessão (04/12/2026). Confirmação formal do jurídico ou do encarregado segue pendente, conforme o item 2 |

## 2. Antes de descartar (checklist de decisão)

- [ ] **Responsável nomeado** (nome e papel) para a custódia até o descarte e para executar o procedimento. Indicado em 04/12/2026: **Tiago**.
- [ ] **Finalidade residual**: confirmar por escrito que o backup **não é mais necessário** (o site novo não depende dele; a migração foi concluída em 21/11/2026).
- [ ] **Sem obrigação de guarda**: o jurídico/encarregado confirma que não há dever legal, contábil, fiscal ou contratual de manter esses dados (por exemplo, registros de doação ou pedidos). Se houver, **não descarte**: siga o caminho "reter cifrado" do item 6.
- [ ] **Outras cópias**: listar onde mais o arquivo pode existir (ver item 3). Verificado em 04/12/2026, informado pela coordenação: nenhuma outra cópia encontrada.
- [ ] **Aviso à agência**: pedir que ela descarte as suas cópias e confirme por escrito (a agência é uma terceira parte que também tem o dado). Aviso enviado em 04/12/2026; confirmação escrita da agência pendente.

## 3. Onde procurar outras cópias (sem abrir arquivos)

Confira, pelo nome e tamanho dos arquivos (não pelo conteúdo):

- Sincronização em nuvem da pasta onde o arquivo está (OneDrive, Google Drive, Dropbox): se a pasta sincroniza, o arquivo existe **também** na nuvem e na lixeira da nuvem.
- Lixeira do Windows e pastas de download/e-mail por onde o arquivo foi recebido (anexos, links de transferência).
- Cópias de segurança do computador (Histórico de Arquivos, imagem do sistema, disco externo).
- Cópias que a análise de migração tenha extraído (a documentação diz que foram apagadas; **confirmar**).
- Plataformas de transferência usadas pela agência (links ainda válidos).

## 4. Procedimento de descarte (executado pelo responsável)

1. **Inventário sem abrir** (PowerShell). Registra só nome, tamanho, data e SHA-256 (o hash é calculado sobre os bytes, sem exibi-los). Rode na pasta do backup:

    ```powershell
    $pasta = "<caminho da pasta do backup legado>"
    Get-ChildItem -LiteralPath $pasta -Recurse -File |
      Select-Object @{n='Arquivo';e={$_.FullName.Substring($pasta.Length)}}, Length, LastWriteTimeUtc,
        @{n='SHA256';e={(Get-FileHash -LiteralPath $_.FullName -Algorithm SHA256).Hash}} |
      Export-Csv -NoTypeInformation -Encoding UTF8 "$env:TEMP\inventario-descarte.csv"
    ```

    Guarde o CSV **fora do repositório** (ele só tem nomes, tamanhos e hashes). Revise se algum **nome de arquivo** contém dado pessoal; se contiver, não o publique.
2. **Confirme** o responsável e o termo (item 5) **antes** de apagar.
3. **Apague** os arquivos (e a pasta). Em seguida, esvazie a lixeira e remova as cópias do item 3.
4. **Sobrescreva o espaço livre** da unidade (limita a recuperação do que foi apagado):

    ```powershell
    cipher /w:"<pasta que continha o backup>"
    ```

    **Limite honesto:** em SSD, o sobrescrever do espaço livre **não garante** a eliminação (nivelamento de desgaste). A medida mais forte é manter a unidade com criptografia de disco ativa (BitLocker) e, se o equipamento for descartado ou trocado, apagar a chave ou formatar com *secure erase* do fabricante. Registre qual medida foi usada.
5. **Verifique**: a pasta não existe mais; uma busca por nomes e tamanhos do inventário não encontra os arquivos na estação, na nuvem sincronizada e na lixeira.
6. **Credenciais**: troque (ou desative) a senha de administrador do WordPress que acompanhou o backup e qualquer credencial que o legado possa ter exposto. Isto continua pendente no [Checklist de Go-live](go-live-checklist.md).
7. **Termo**: preencha e arquive o termo abaixo (cópia fora do GitHub). No repositório, registre apenas "descarte realizado em AAAA-MM-DD", sem nomes de arquivo se eles revelarem pessoas.

### Se for preciso reter (alternativa, não escolhida)

Só se o item 2 identificar obrigação de guarda: mover para armazenamento **cifrado** (por exemplo, arquivo GPG ou volume cifrado), com chave no cofre, acesso mínimo (duas pessoas), **prazo de expiração** e data de descarte registrada, e atualizar o [Inventário de Retenção](../security/data-retention.md) com a base legal aprovada. A LGPD manda eliminar os dados quando termina o tratamento, salvo as hipóteses de conservação previstas na própria lei (art. 16); a base **precisa** vir do jurídico, não desta página.

## 5. Modelo do termo de descarte

Preencha e arquive fora do repositório. **Não inclua conteúdo, nomes de pessoas nem credenciais.**

| Campo | Preenchimento |
|---|---|
| Responsável pela custódia / pelo descarte (nome e papel) | |
| Autorizado por (diretoria / encarregado) e data | |
| Finalidade residual verificada: o backup não é mais necessário? | Sim / Não (justificativa) |
| Obrigação de guarda verificada pelo jurídico? | Sim, inexistente / Existe (então **não** descarte) |
| Local original (pasta/unidade) | |
| Inventário (nomes, tamanhos, datas, SHA-256) arquivado em | |
| Outras cópias encontradas e como foram tratadas (nuvem, lixeira, e-mail, disco externo, agência) | |
| Confirmação escrita da agência sobre as cópias dela | Recebida em AAAA-MM-DD / Pendente |
| Método de eliminação (apagar + esvaziar lixeira + `cipher /w` + criptografia de disco ativa?) | |
| Data e hora do descarte | |
| Verificação posterior (busca por nome/tamanho/hash sem resultado) feita por e data | |
| Credenciais do WordPress trocadas ou instalação desativada | Sim, em AAAA-MM-DD / Pendente |
| Assinatura do responsável e de uma testemunha | |

## 6. Registro do descarte (30/11/2026)

!!! info "Declaração do responsável, não verificada pelo assistente"
    Em 30/11/2026, `pedrohpsantos` (coordenação) declarou, no chat da sessão, que **excluiu o backup do WordPress e esvaziou a lixeira**. O assistente **nunca abriu nem copiou o conteúdo** e **não tem como verificar** a exclusão: o que segue é o registro da declaração.

| Campo do termo (seção 5) | Registro |
|---|---|
| Responsável pelo descarte | `pedrohpsantos` (coordenação) |
| Data do descarte | 30/11/2026 (hora não informada) |
| Método | Exclusão dos arquivos e **lixeira esvaziada** (declarado) |
| Inventário (nomes, tamanhos, SHA-256) | **Não informado** se foi gerado antes de apagar |
| `cipher /w` / criptografia de disco | **Não informado** |
| Outras cópias (nuvem sincronizada, e-mail, disco externo, agência) | **Não informado** |
| Confirmação escrita da agência | **Não informado** |
| Credenciais do WordPress trocadas ou instalação desativada | **Não informado** (continua pendente no [Checklist de Go-live](go-live-checklist.md)) |
| Assinatura e testemunha | **Não informado** |

## 7. Critérios da issue #30: estado em 30/11/2026

| Critério | Estado |
|---|---|
| Responsável e finalidade documentados | **Atendido em parte**: responsável registrado (`pedrohpsantos`); finalidade residual "nenhuma" **declarada**, sem confirmação escrita |
| Retenção e acesso aprovados | Decisão de **não reter** registrada e executada pela coordenação; aprovação formal da diretoria/encarregado **não registrada** |
| Backup cifrado ou descartado de forma verificável | **Declarado, não verificável**: faltam inventário prévio, tratamento de outras cópias e confirmação da agência |
| Nenhuma credencial ou dado pessoal copiado para GitHub, logs ou artefatos | **Verdadeiro até aqui**: o conteúdo nunca foi aberto nem copiado para escrever este documento |

A issue [#30](https://github.com/purelifeministriesbrasil/documentation/issues/30) só fecha quando os campos "Não informado" acima forem preenchidos ou aceitos formalmente.
