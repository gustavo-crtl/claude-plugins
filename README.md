# claude-plugins

Três plugins do Claude Code para quem cria site ou app com IA, instalados a partir de uma lista só.

[English below](#english) · Página da série: [gustavojuvencio.com/serie](https://gustavojuvencio.com/serie/)

| Quando | Plugin | Pergunta que ele responde |
|---|---|---|
| Antes de começar | [site-builder](https://github.com/gustavo-crtl/claude-site-builder) | O que usar em cada parte e quanto custa? |
| Enquanto constrói | [dev-explained](https://github.com/gustavo-crtl/claude-dev-explained) | O que é isso que a IA criou no meu projeto? |
| Antes de lançar | [app-safety](https://github.com/gustavo-crtl/claude-app-safety) | Tem alguma brecha que vai me dar problema? |

## Instalar

No Claude Code (terminal, VS Code ou aba **Code** do Claude Desktop), uma linha de cada vez:

```text
/plugin marketplace add gustavo-crtl/claude-plugins
/plugin install site-builder@gustavojuvencio
/plugin install dev-explained@gustavojuvencio
/plugin install app-safety@gustavojuvencio
```

A primeira linha cadastra a lista. As outras são independentes: instale só o que for usar. Precisa do Node 18 ou mais novo.

## Usar

| Comando | O que faz |
|---|---|
| `/site-builder:site` | Entrevista curta e plano com ferramentas, custo por mês, passos e checklist jurídico |
| `/dev-explained:explain webhook` | Explica uma palavra com os arquivos do seu projeto |
| `/app-safety:safety` | Procura 20 falhas de segurança no código local |
| `/app-safety:safety all` | As 20 falhas e mais 7 pontos de LGPD e direito do consumidor |

## Já instalei um deles pelo repositório próprio

Continua funcionando. Para passar a usar esta lista, desinstale o antigo antes; senão o mesmo plugin fica instalado duas vezes. Exemplo com o app-safety:

```text
/plugin uninstall app-safety@claude-app-safety
/plugin install app-safety@gustavojuvencio
```

## Como funciona

Este repositório só tem a lista, em `.claude-plugin/marketplace.json`. O código, os testes, as versões e as issues ficam no repositório de cada plugin, e a instalação busca a versão atual de lá.

Para conferir a lista depois de uma mudança: `claude plugin validate .`

## English

Three Claude Code plugins for people building a site or app with AI, installed from a single list. Series page: [gustavojuvencio.com/en/series](https://gustavojuvencio.com/en/series/).

| When | Plugin | The question it answers |
|---|---|---|
| Before you start | [site-builder](https://github.com/gustavo-crtl/claude-site-builder) (made for Brazil, in Portuguese) | What should I use for each part, and what does it cost? |
| While you build | [dev-explained](https://github.com/gustavo-crtl/claude-dev-explained) | What is this thing the AI created in my project? |
| Before you launch | [app-safety](https://github.com/gustavo-crtl/claude-app-safety) | Is there a gap that will get me in trouble? |

Run the four lines under [Instalar](#instalar), one at a time. The first adds the list; the others are independent, so install only what you need. Requires Node 18 or newer. This repository only holds the list: code, tests, versions and issues live in each plugin's own repository.

## Aviso / Disclaimer

Projetos independentes, sem vínculo com a Anthropic. Não substituem auditoria de segurança, advogado nem contador.

Independent projects, not affiliated with Anthropic. They do not replace a security audit, a lawyer or an accountant.

## Licença / License

MIT.
