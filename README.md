# bindnet-vpn-snx

Liga o [Bindnet](https://github.com/manoxum/bindnet) à rede interna de uma organização por um gateway Check Point
(cliente SNX), mantém a ligação e encaminha para lá só as redes que o gateway anuncia. O
resto da internet não passa por aqui. Desenho e limites em
[vpn.md](https://github.com/manoxum/bindnet/blob/main/docs/SoT/vpn.md), secção «Rede interna (SNX)».

**Ainda não foi testado contra um gateway real.**

## Os dois maiores desafios

Vêm antes de qualquer função nova e nunca se dão por concluídos
([regra completa](https://github.com/manoxum/bindnet/blob/main/AGENTS.md)):

1. **Latência e qualidade**: só as redes anunciadas passam por aqui; o resto não pode ganhar atraso.
2. **Segurança**: dá acesso à rede interna de uma organização: só aos dispositivos escolhidos e nunca com credenciais nos logs.

## Software de terceiros

`client/snx_install_linux30.sh` é o instalador da Check Point (build 800010003): software
**proprietário**, que não pertence a este projeto. O `Dockerfile` extrai dele o binário
`snx`. Confirme que a licença permite redistribuí-lo antes de publicar o ficheiro ou uma
imagem que o contenha.

## Estrutura

Go sem dependências externas:

- `cmd/vpn-snx`: arranque, firewall e servidor HTTP.
- `internal/client`: conversa com o programa `snx` (palavra-passe, certificado, sessão).
- `internal/link`: configuração guardada, supervisão, rotas e firewall do contentor.
- `internal/api`: API privada.
- `client/`: só o instalador de terceiros.

## API privada

Porta 4576, só na rede interna, com `Authorization: Bearer` (`VPN_EGRESS_TOKEN`):

- `GET /health` (sem token).
- `GET /snx`: estado, redes anunciadas e impressão digital do gateway.
- `PUT /snx` `{server, username, password}`; `DELETE /snx` esquece tudo.
- `POST /snx/connect`, `POST /snx/disconnect`.
- `POST /snx/trust` `{fingerprint}`: confirma o certificado mostrado à pessoa.

## Compilar e testar

```sh
go build ./... && go vet ./... && go test -race ./...
docker build -t bindnet-vpn-snx-test .
```

Os testes não ligam a nenhum gateway. O cliente é um binário x86 de 32 bits: a imagem só
existe para `linux/amd64`.

## Configuração

`VPN_EGRESS_TOKEN` (mínimo 24 caracteres, o mesmo do `bindnet-vpn-egress`) é a única
variável; sem ela o serviço fica inativo. Gateway e credenciais definem-se no painel e
ficam no volume `vpn_snx_data` (`/data/snx.json`, 0600).

## Relação com os outros serviços

`bindnet-backend` configura e lê o estado; `bindnet-worker` encaminha no host as redes
anunciadas para o IP fixo deste contentor (`VPN_SNX_IP`, no Compose). As permissões
(`NET_ADMIN`, `/dev/net/tun`) estão no `docker-compose.services.yml` do
[repositório principal](https://github.com/manoxum/bindnet).
