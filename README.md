# Hermes para Android

APK do painel web do Hermes para Android. Cliente WebView em tela cheia, com endereço de servidor configurável e atualização pelo próprio app.

**Baixar:** [hermes-android.apk](https://github.com/carlossaldanha/hermes-android/releases/latest/download/hermes-android.apk)
**Página:** https://carlossaldanha.github.io/hermes-android/

## Dados do pacote

| Item | Valor |
|---|---|
| Package | `com.hermes.mobile` |
| Versão | 1.4 (versionCode 5) |
| Android mínimo | 7.0 (API 24) |
| targetSdk | 34 |
| Tamanho | 1.582.325 bytes (~1.5 MB) |
| SHA-256 | `745fd3087b27d7672469db3f8307bc9a8b500b8384082bae8b50850932c69f44` |
| Assinatura | release, `CN=Hermes Mobile, O=Carlos, C=BR` |

## Atualizações

O app consulta `api.github.com/repos/carlossaldanha/hermes-android/releases/latest`:

- ao abrir, no máximo uma vez a cada 24 h;
- a qualquer momento pelo menu ⋮ → **Verificar atualização**.

Se houver versão maior, mostra o diálogo com versão e tamanho, baixa o APK com o `DownloadManager` (polling do status a cada 2 s — o broadcast `ACTION_DOWNLOAD_COMPLETE` não chega com `RECEIVER_NOT_EXPORTED`) e abre o instalador pelo `FileProvider` (`com.hermes.mobile.updates`). Na primeira vez o Android pede para autorizar o Hermes a instalar apps (`REQUEST_INSTALL_PACKAGES`); o app abre essa tela quando a permissão falta.

## Desempenho

**Modo desempenho** (menu ⋮ → Modo desempenho; liga sozinho quando `ActivityManager.isLowRamDevice()` é verdadeiro): injeta CSS que remove animações, transições, `backdrop-filter`, `filter`, sombras e troca webfonts pela fonte do sistema; além disso bloqueia `fonts.googleapis.com` e `fonts.gstatic.com` no `shouldInterceptRequest`.

Medido no emulador com uma página de estresse (150 cards com blur/gradientes/animação), 8 rolagens:

| Métrica | Desligado | Ligado |
|---|---:|---:|
| Frames janky | 88/149 (59,1%) | 3/186 (1,6%) |
| 90º percentil | 65 ms | 28 ms |
| 95º percentil | 73 ms | 30 ms |
| Carga com cache frio | 372 ms | 57 ms |

## Configuração

O endereço não é fixo no código. Na primeira abertura o app pede a URL; o menu ⋮ reabre a configuração.

- Aceita `http://host:porta` e `https://host:porta`. Sem esquema, assume `http://`.
- Padrão: `http://smarttechserver.ddns.net:9120`
- Opção **Ignorar certificado HTTPS próprio** para servidores com certificado autoassinado.

## Instalação manual

1. Baixe o APK no celular.
2. Permita instalar apps de fontes desconhecidas para o navegador/gerenciador de arquivos.
3. Instale, abra e informe o endereço do servidor.
4. Faça login no painel — a sessão fica salva.

## Microfone

O WebView segue a regra do navegador: `getUserMedia` exige contexto seguro. Em `http://` a página recebe `navigator.mediaDevices === undefined` e mostra o aviso de conexão segura.

Para usar o microfone, sirva o painel por HTTPS (Tailscale Serve, proxy TLS ou túnel) e aponte o app para essa URL. Com certificado válido, deixe "Ignorar certificado" desligado.

## Verificação de integridade

```bash
sha256sum hermes-android.apk
# 745fd3087b27d7672469db3f8307bc9a8b500b8384082bae8b50850932c69f44
```

```powershell
Get-FileHash hermes-android.apk -Algorithm SHA256
```
