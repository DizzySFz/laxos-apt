# Repositório APT do LaxOS

Pacotes `laxos-*` do LaxOS (Debian 13 trixie, amd64), assinados, e as imagens ISO nas [Releases](https://github.com/DizzySFz/laxos-apt/releases).

O LaxOS já vem com este repositório configurado. Para conferir ou configurar à mão:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/laxos.asc https://dizzysfz.github.io/laxos-apt/laxos.asc
echo "deb [signed-by=/etc/apt/keyrings/laxos.asc] https://dizzysfz.github.io/laxos-apt trixie main" | sudo tee /etc/apt/sources.list.d/laxos.list
sudo apt update
```

Impressão digital da chave (confira antes de confiar):

```
38BB BB41 8134 A9B9 3735  F4D2 3035 D914 E2D0 79FC
```

- Chave mestra ed25519, válida até 18/12/2028; assina com uma subchave ed25519 (`7475805D985E524A`) válida até 19/12/2027.
- A chave privada nunca fica neste repositório; os arquivos `Release` chegam aqui já assinados.
- Versão anterior de cada pacote: componente `previous` (para voltar atrás, acrescente `previous` à linha acima e use `sudo apt install pacote=versão`).

Conferir uma ISO baixada: `sha256sum -c LaxOS-….iso.sha256`.
