# Hermes para Android

APK do painel web do Hermes para Android. Cliente WebView em tela cheia, com endereço de servidor configurável.

**Baixar:** [hermes-android-1.0.apk](https://github.com/carlossaldanha/hermes-android/releases/latest/download/hermes-android-1.0.apk)
**Página:** https://carlossaldanha.github.io/hermes-android/

## Dados do pacote

| Item | Valor |
|---|---|
| Package | `com.hermes.mobile` |
| Versão | 1.0 (versionCode 1) |
| Android mínimo | 7.0 (API 24) |
| targetSdk | 34 |
| Tamanho | 80.640 bytes |
| SHA-256 | `cfae923593ed904d35454cd8d215de431134c758ce7d7a1b1ff0781b0a468b9e` |
| Assinatura | release, `CN=Hermes Mobile, O=Carlos, C=BR` |

## Configuração

O endereço não é fixo no código. Na primeira abertura o app pede a URL; o menu `⋮` reabre a configuração.

- Aceita `http://host:porta` e `https://host:porta`. Sem esquema, assume `http://`.
- Padrão: `http://smarttechserver.ddns.net:9120`
- Opção **Ignorar certificado HTTPS próprio** para servidores com certificado autoassinado.

## Instalação

1. Baixe o APK no celular.
2. Permita instalar apps de fontes desconhecidas para o navegador/gerenciador de arquivos.
3. Instale, abra e informe o endereço do servidor.
4. Faça login no painel — a sessão fica salva.

## Verificação de integridade

```bash
sha256sum hermes-android-1.0.apk
# cfae923593ed904d35454cd8d215de431134c758ce7d7a1b1ff0781b0a468b9e
```

```powershell
Get-FileHash hermes-android-1.0.apk -Algorithm SHA256
```

## Microfone

O WebView segue a regra do navegador: `getUserMedia` exige contexto seguro. Em `http://` a página recebe `navigator.mediaDevices === undefined` e mostra o aviso de conexão segura.

Para usar o microfone, sirva o painel por HTTPS (Tailscale Serve, proxy TLS ou túnel) e aponte o app para essa URL. Com certificado válido, deixe "Ignorar certificado" desligado.
