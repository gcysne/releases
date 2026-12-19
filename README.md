# Releases

Instaladores assinados dos produtos da cysne.cloud. Só os arquivos de cada
versão ficam aqui; o código não é público.

Cada versão traz `release.json`, a sua assinatura `release.json.sig`
(Ed25519) e `SHA256SUMS`. Os servidores conferem a assinatura com a chave
pública `release-pubkey.pem` antes de instalar uma atualização.
