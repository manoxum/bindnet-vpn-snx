# Instruções para agentes — bindnet-vpn-snx

Leia também o [README.md](README.md) e, antes de mudar comportamento,
[vpn.md](https://github.com/manoxum/bindnet/blob/main/docs/SoT/vpn.md), secção «Rede interna (SNX)».

## Os dois maiores desafios

Vêm antes de qualquer função nova e nunca se dão por concluídos
([regra completa](https://github.com/manoxum/bindnet/blob/main/AGENTS.md)):

1. **Latência e qualidade**: só as redes anunciadas passam por aqui; o resto não pode ganhar atraso.
2. **Segurança**: dá acesso à rede interna de uma organização: só aos dispositivos escolhidos e nunca com credenciais nos logs.

Quem mexer no caminho da imagem, do som ou do controle mede **antes e depois**; se piorar, não se entrega.

## Segurança — leia antes de agir

**Nunca sem confirmação explícita do utilizador:**

- Correr o programa no host: ao arrancar instala regras `nft`, e a ligação reescreve o
  `/etc/resolv.conf`. Só pode correr no seu contentor.
- Subir ou reiniciar o serviço, ou ligar a um gateway real. É a rede de uma organização:
  tentativas falhadas podem **bloquear a conta** da pessoa.
- Executar `client/snx_install_linux30.sh`. O `Dockerfile` só extrai o binário.
- Mexer no volume `vpn_snx_data`.

**O instalador de terceiros** (`client/`) é proprietário da Check Point. Não o edite,
reformate, divida, descompacte para o repositório nem substitua por outra versão sem o
utilizador pedir. O `Dockerfile` conta com o arquivo a começar na linha 80 e as regras de
tamanho não se aplicam a ele. Não publique imagens sem a licença confirmada.

**Invariantes que não podem cair:**

- A palavra-passe nunca volta à API nem aparece em logs, erros ou argumentos de comandos.
  A guardada nunca é enviada a outro gateway: mudar o servidor obriga a escrevê-la.
- A impressão digital do gateway é confirmada pela pessoa; nunca aceite uma sozinho.
- Uma palavra-passe recusada **para** as tentativas.
- Só passa tráfego da rede do stack para o túnel, e as respostas. Do outro lado ninguém
  inicia ligações para cá. Rotas mais largas do que um /8 não são encaminhadas.
- O DNS original do contentor é reposto quando a ligação cai.
- Tudo exige o Bearer, comparado em tempo constante, exceto `/health`; sem token válido o
  serviço fica parado.
- O contentor não recebe outros segredos, `privileged`, `docker.sock`, rede do host nem
  portas publicadas.

## Convenções

- **Identificadores em inglês** (ficheiros, funções, variáveis, campos JSON, colunas
  SQL). **Logs, comentários e textos para pessoas em português**, no padrão
  `[vpn-snx] mensagem`.
- **Máximo de 150 linhas por ficheiro** de implementação (código, testes e scripts) e
  **10 ficheiros por pasta** (testes incluídos, subpastas não contam). Ao passar do
  limite, divida por responsabilidade em subdomínios com nome de negócio, nunca
  `utils`, `misc` ou `part2`. Não comprima linhas nem corte comentários úteis.
- Cada ficheiro e função tem um propósito único. Antes de escrever algo novo, procure
  o que já existe e reutilize. Sem abstrações nem opções especulativas.
- Go sem dependências externas (`go.mod` sem `require`): mantenha assim.
- Gateway e credenciais configuram-se no painel, nunca por variáveis de ambiente.

## Validar

```sh
gofmt -l . && go build ./... && go vet ./... && go test -race ./...
# estrutura: não deve listar nada
git ls-files -co --exclude-standard | grep -E '\.(go)$' | xargs wc -l | awk '$1 > 150 && $2 != "total"'
git ls-files -co --exclude-standard | grep -E '\.(go)$' | sed 's|/[^/]*$||' | sort | uniq -c | awk '$1 > 10'
```

Diga na resposta final o que ficou por validar com um gateway real.

## Compatibilidade entre Bindnets

Este serviço não fala com outros Bindnets: a API é interna ao stack. A regra do projeto aplica-se na mesma a **toda** alteração: antes de concluir,
confirme se mudou algo que dois Bindnets de versões diferentes trocam entre si
(`/discover/*`, `/api/mesh/pairing/*`, ficheiros, CA remota, caminhos `/_bindnet/*`).

- Sem quebra, `MIN_COMPATIBLE` fica como está; com quebra, sobe para a primeira versão
  que já tem a mudança. Prefira mudanças aditivas.
- O valor (`x-bindnet-compat` em `docker-compose.services.yml`) e o registo vivem no
  repositório principal: Histórico de [compatibility.md](https://github.com/manoxum/bindnet/blob/main/docs/SoT/compatibility.md) e
  linha `Compatibilidade:` no `CHANGELOG.md`. «Sem impacto no protocolo entre nós»
  também se regista.
- Diga o resultado na resposta final; sem acesso ao principal, inclua o texto a registar.

## Dentro do repositório principal

Este repositório é o submódulo `services/bindnet-vpn-snx` de [bindnet](https://github.com/manoxum/bindnet). Quando
trabalha a partir de lá:

- o `AGENTS.md` da raiz **também** se aplica;
- uma alteração aqui pede dois commits: primeiro neste submódulo, depois no
  principal, a atualizar o ponteiro do submódulo;
- `CHANGELOG.md`, `VERSION`, os `docker-compose*.yml`, o `.env.example` e a fonte
  de verdade (`docs/SoT/`) vivem no principal. Se mudar comportamento, variáveis
  ou portas, atualize-os na mesma tarefa; sem acesso a eles, diga na resposta
  final o que falta atualizar.

## Commits e segredos

- Autor e committer são **só** os do git já configurado: não altere `user.name` nem
  `user.email`, nem use `--author`.
- Mensagens limpas, com título curto e corpo explicativo. Nada de `Co-Authored-By`,
  «Generated with…» ou outra menção a ferramentas de IA em commits, pull requests,
  código ou documentação.
- Faça commit ou push só quando lho pedirem.
- O repositório é **público**: nunca commite `.env`, senhas, tokens, chaves,
  certificados privados, perfis de VPN, nomes de máquinas nem endereços da rede do
  operador. Em exemplos e testes use valores fictícios (`example.com`, `192.0.2.0/24`).
