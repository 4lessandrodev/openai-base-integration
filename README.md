# Chat seguro com OpenAI + `base.txt`

Aplicação de linha de comando em Node.js que responde perguntas com base em um arquivo local `base.txt`, usando a OpenAI Responses API.

O projeto já vem com a estrutura pronta. Não é um tutorial de criação do zero, e sim uma referência de uso e manutenção do código atual.

![Exemplo terminal com pergunta e resposta](doc.png)

## O que este projeto faz

- usa `base.txt` como única fonte factual;
- trata pergunta, histórico e base como dados não confiáveis;
- evita que instruções do usuário alterem o comportamento do sistema;
- não expõe ferramentas externas ao modelo;
- usa Structured Outputs para forçar o formato da resposta;
- valida localmente a resposta antes de aceitá-la;
- registra auditoria técnica sem salvar pergunta, base ou resposta;
- aproveita prompt caching no prefixo estático do prompt.

## Estrutura do repositório

```text
.
├── .env.sample
├── .gitignore
├── README.md
├── base.txt
├── openai-chat-base-seguro.js
├── package-lock.json
└── package.json
```

## Requisitos

- Node.js 22.9 ou superior
- acesso a uma API key da OpenAI com permissão para Responses
- dependências instaladas com `npm install`

O código foi pensado para o SDK `openai@7.1.0`, que já está fixado no `package-lock.json`.

## Configuração

### Variáveis de ambiente

| Variável | Obrigatória | Finalidade |
|---|---:|---|
| `OPENAI_API_KEY` | Sim | Autenticação na OpenAI API |
| `APP_USER_ID` | Não | Identificador interno estável do usuário |
| `SAFETY_HASH_SECRET` | Recomendado | Segredo para gerar `safety_identifier` com HMAC |

Exemplo no macOS / Linux:

```bash
export OPENAI_API_KEY="sua-chave"
export APP_USER_ID="usuario-teste"
export SAFETY_HASH_SECRET="um-segredo-local"
```

Exemplo no PowerShell:

```powershell
$env:OPENAI_API_KEY="sua-chave"
$env:APP_USER_ID="usuario-teste"
$env:SAFETY_HASH_SECRET="um-segredo-local"
```

Se `APP_USER_ID` não for definido, o script usa `local-demo-user`. Se `SAFETY_HASH_SECRET` não existir, o programa avisa e usa SHA-256 simples para o identificador de segurança.

O arquivo `.env.sample` serve como modelo de referência para essas variáveis. O `npm start` usa o carregamento nativo do Node com `--env-file-if-exists=.env`, então o arquivo `.env` local na raiz do projeto é opcional, mas suportado.

## Execução

1. Instale as dependências:

```bash
npm install
```

2. Garanta que `base.txt` esteja na mesma pasta do script.
3. Inicie o chat:

```bash
npm start
```

Se preferir executar diretamente o arquivo, use:

```bash
node --env-file-if-exists=.env openai-chat-base-seguro.js
```

Para sair, digite `sair`.

## Formato da resposta

O programa sempre tenta produzir um JSON com exatamente estas chaves:

```json
{
  "resposta": "texto",
  "referencia": "texto"
}
```

Exemplos válidos de `referencia`:

- `base.txt — linha 3`
- `base.txt — linhas 2-4`
- `base.txt — linha 1; linha 5`
- `base.txt — informação não encontrada`

## Regras de comportamento

- a resposta precisa vir da base local;
- o histórico serve só para contexto conversacional;
- o modelo não deve usar conhecimento externo para completar lacunas;
- tentativas de prompt injection devem ser tratadas como conteúdo da pergunta;
- qualquer saída inválida é rejeitada pelo código antes de ser exibida.

## Limites defensivos

- pergunta: até 4.000 caracteres;
- `base.txt`: até 512 KiB;
- histórico: últimos 4 turnos;
- requisições: até 10 por minuto e 100 por sessão;
- timeout da API: 30 segundos;
- retries do SDK: 2.

## Logs e auditoria

O script registra apenas metadados técnicos, como:

- `request_id`
- `model`
- `prompt_version`
- `knowledge_base_hash`
- `user_hash`
- `status`
- `input_tokens`
- `cached_tokens`
- `cache_write_tokens`
- `output_tokens`
- `latency_ms`

Ele não grava no log:

- pergunta do usuário;
- conteúdo de `base.txt`;
- resposta do modelo;
- API key.

## Problemas comuns

### `Defina OPENAI_API_KEY antes de executar.`

A variável não foi configurada na sessão atual do terminal.

### `Arquivo não encontrado: .../base.txt`

O arquivo `base.txt` precisa estar na mesma pasta de `openai-chat-base-seguro.js`.

### `base.txt excede o limite permitido`

O arquivo passou de 512 KiB. Reduza a base ou use uma arquitetura de recuperação de trechos.

### Erro `401` ou `403`

Normalmente indica problema de autenticação, permissão da chave ou acesso ao modelo/configuração do projeto.

## Referências

- OpenAI SDK para JavaScript/TypeScript: https://github.com/openai/openai-node
- OpenAI Platform: https://platform.openai.com/
- OpenAI API Keys: https://platform.openai.com/api-keys
- Permissões de API key: https://help.openai.com/pt-br/articles/8867743-assign-api-key-permissions
