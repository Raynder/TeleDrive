# Auditoria de segurança e privacidade — TeleDrive (fork Raynder)

Data: 2026-12-03 · Commit analisado: `49e7e8a` (upstream v1.6.0)
Método: varredura dirigida de todo o código (`android`, `shared`, `desktop`, `ui`, scripts Gradle e CI) por capacidades sensíveis, com leitura completa dos arquivos que as usam. Não é uma auditoria formal das 62 mil linhas nem das bibliotecas de terceiros (TDLib, VLC etc.).

## Veredito

**Nenhum comportamento malicioso, oculto ou invasivo encontrado.** O app só fala com o Telegram e (opcionalmente) com a API pública do GitHub para checar versão. Não há telemetria, analytics, coleta de identificadores do aparelho, leitura de contatos/SMS/localização, código baixado e executado em tempo de execução, nem envio de logs.

Há **3 pontos de atenção de configuração** (não são falhas de segurança) — ver seção "Pontos de atenção".

---

## 1. Para onde o app se conecta (todas as saídas de rede)

| Destino | Onde | O que envia | Quando |
|---|---|---|---|
| Servidores do Telegram (via TDLib / tdlight) | `TdLibTelegramClient.kt` (Android), `DesktopTelegramClient.kt` (desktop) | Login, arquivos, legendas, comandos da API | Sempre (é o armazenamento) |
| `api.github.com/repos/Mahmud0808/TeleDrive/releases/latest` | `shared/.../core/update/UpdateChecker.kt` | GET anônimo, User-Agent `TeleDrive`, nenhum dado do usuário | Checagem de atualização (ligada por padrão, desligável) |
| Proxy configurado pelo usuário + IP `149.154.167.51:443` (datacenter do Telegram) | `shared/.../core/proxy/ProxyProbe.kt` | Handshake de teste SOCKS5/HTTP/MTProto | Só quando o usuário testa um proxy |
| `127.0.0.1` porta aleatória | `shared/.../core/media/LocalStreamServer.kt` | Servidor HTTP **só no loopback**, para o player de vídeo; URLs com token aleatório de 128 bits; só GET/HEAD | Durante reprodução de vídeo |

Não existe nenhum outro cliente HTTP/socket no código do app (procurado: `HttpURLConnection`, `Socket`, `OkHttp`, `Ktor`, `Retrofit`, `HttpClient`, `InetAddress`). Os demais links (GitHub, `t.me/DrDsProjects`, Buy Me a Coffee, `my.telegram.org`) só abrem no navegador se o usuário clicar.

Observação: **prévia de link** (`linkPreviews`, ligada por padrão) pede ao Telegram (`GetLinkPreview`) a prévia de URLs que aparecem nas notas — ou seja, o Telegram vê essas URLs.

## 2. O que o app faz com a sua conta do Telegram

Lista completa das chamadas TDLib usadas e o propósito:

- **Login/sessão:** `SetAuthenticationPhoneNumber`, `CheckAuthenticationCode/Password/Email…`, `RequestQrCodeAuthentication`, `LogOut`, `GetMe`, `GetCountries`.
- **Canal de armazenamento:** `CreateNewSupergroupChat` (cria canal privado "TeleDrive"), `SetChatTitle`, `SetChatPhoto`, `SetChatDescription` (grava um marcador), `DeleteChat` (só quando você exclui um drive).
- **Arquivos:** `SendMessage` + `InputMessageDocument` (upload), `EditMessageMedia/Caption`, `DeleteMessages`, `DownloadFile`, `ReadFilePart`, `SearchChatMessages` (filtro: documentos).
- **Proxy/rede:** `AddProxy`, `TestProxy`, `SetNetworkType` etc.

**Leitura da lista de chats** (`GetChats`, `LoadChats`, `SearchChats`): usada apenas para localizar o(s) canal(is) do drive. O código lê só **título e tipo** de cada chat, e só aceita um canal que seja **canal privado criado por você** (`ChatMemberStatusCreator`, sem username público) com o título "TeleDrive" ou o marcador na descrição (`TdLibTelegramClient.kt:668-860`). **Não lê mensagens de outras conversas, não lê contatos, não envia mensagens para ninguém além do próprio canal.**

Efeito colateral menor: se você já tiver um canal privado seu chamado exatamente "TeleDrive", o app o "adota" e acrescenta um marcador à descrição.

## 3. Permissões Android (`android/src/main/AndroidManifest.xml`)

| Permissão | Uso |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Telegram; detectar Wi‑Fi/dados móveis |
| `POST_NOTIFICATIONS` | Progresso de transferências, aviso de atualização |
| `WAKE_LOCK`, `FOREGROUND_SERVICE(_DATA_SYNC)` | Uploads/downloads em segundo plano |
| `RECEIVE_BOOT_COMPLETED` | O receiver não faz nada além de acordar o processo (`BootCompletedReceiver.kt` está vazio) |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Backup em segundo plano |
| `USE_BIOMETRIC` | Bloqueio do app |
| `READ_MEDIA_IMAGES/VIDEO`, `READ/WRITE_EXTERNAL_STORAGE` (versões antigas) | Galeria e backup de fotos |
| `MANAGE_EXTERNAL_STORAGE` | Acesso amplo a arquivos — backup de pastas personalizadas |

**Não pede:** contatos, SMS, ligações, localização, câmera, microfone, acessibilidade, administrador do dispositivo, lista de apps instalados. Nenhum identificador do aparelho (`ANDROID_ID`, IMEI, MAC) é lido.

Componentes exportados: apenas a `MainActivity` (abrir o app e receber "Compartilhar com…"). Serviços, receivers e o `FileProvider` são `exported=false`. Backup na nuvem do Google e transferência entre aparelhos estão **desativados de propósito** (`data_extraction_rules.xml`) para a sessão do Telegram não vazar.

## 4. Desktop: o que mexe no sistema

| Ação | Arquivo | Detalhe |
|---|---|---|
| Iniciar com o computador | `desktop/.../startup/DesktopAutoStart.kt` | Windows: valor `TeleDrive` em `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`; macOS: LaunchAgent; Linux: `~/.config/autostart`. **Ligado por padrão** e só funciona na versão instalada (jpackage). |
| Abrir player externo | `desktop/.../media/ExternalMediaPlayer.kt` | Executa VLC/mpv/MPC‑HC/PotPlayer/WMP de caminhos fixos com a URL `127.0.0.1` |
| Mostrar arquivo no Explorer | `DesktopFileRevealer.kt` | `explorer.exe /select,` |
| Detectar Telegram instalado | `DesktopTelegramLinkOpener.kt` | `reg query HKCR\tg` (só leitura) |
| Manter tela ligada no vídeo | `ScreenAwake.kt` | `SetThreadExecutionState` (Windows) |
| Tema escuro no Linux | `LinuxColorScheme.kt` | `gdbus`/`gsettings` (só leitura) |

Todos os comandos têm argumentos fixos; nenhum executa texto vindo da rede.

## 5. Dados locais e criptografia

- Credenciais (`api_id/api_hash`) cifradas: Android Keystore; Windows DPAPI (`DpapiCredentialCipher.kt`).
- Banco da TDLib cifrado com chave própria (`TdlibDatabaseKeyProviderImpl.kt`).
- Criptografia de arquivos (opcional): AES‑256‑GCM em blocos de 64 KB com nonce = salt aleatório + índice e AAD contra reordenação/truncamento (`StreamCrypto.kt`). Frase de recuperação: PBKDF2‑HMAC‑SHA256, 310 mil iterações, salt de 16 bytes (`PassphraseKdf.kt`). Implementação correta pelo que foi lido.
- Logs (`SafeLog`): por regra não contêm telefone, credenciais nem conteúdo. Log de depuração em arquivo só se `debugLogging` for ligado; exportação só manual. **Nunca é enviado a lugar nenhum.**
- "Apagar após upload" (desligado por padrão) só apaga o original se tamanho e SHA‑256 conferirem com o enviado (`TransferExecutor.kt:639`).

## 6. Build e cadeia de suprimentos

- Repositórios: Google, Maven Central, JitPack (só `com.github.tdlibx`), `mvn.mchv.eu` (só `it.tdlight`), `mavenLocal` (só o decodificador FFmpeg, compilado do código‑fonte oficial `androidx/media` no CI).
- Build Windows do desktop baixa `vlc-3.0.21-win64.zip` de `download.videolan.org` / `get.videolan.org` via HTTPS — **sem conferência de checksum**.
- `gradle-wrapper.properties` sem `distributionSha256Sum`.
- Release Android com R8/ProGuard (`isMinifyEnabled = true`). Chave de assinatura vem de secret do GitHub (não está no repo).
- Módulo `website/` é só o site estático (HTML/JS), não entra no app.

---

## Pontos de atenção (recomendações)

1. **Backup automático vem pré‑marcado no onboarding** (`OnboardingUiState.kt`: `autoBackupEnabled=true`, `backupDcim=true`, `backupPictures=true`) **enquanto a criptografia vem desligada** (`encryptFiles=false`). Se aceitar a tela sem olhar, as fotos da câmera vão para o Telegram **sem criptografia**. → Ativar "Criptografar envios" *antes* do primeiro backup, ou desmarcar no onboarding. No fork, considerar inverter esses padrões.
2. **"Iniciar com o computador" ligado por padrão** no desktop instalado. Desligar em Configurações se não quiser.
3. **Checagem de atualização** aponta para o repositório do autor original. No fork, trocar `RELEASES_URL` em `UpdateChecker.kt` para o seu repo ou desligar (`updateCheckEnabled`).
4. Menores: `FileProvider` declara `external-path "."` (amplo, mas não exportado e só concede URIs pontuais); download do VLC sem checksum; prévias de link expõem URLs das notas ao Telegram.

Riscos já conhecidos (de `map_resume.md`) continuam válidos: o app tem acesso total à conta do Telegram (usar conta secundária), Telegram como armazenamento é área cinzenta dos termos, frase de recuperação não pode ser redefinida.

## Limites desta análise

- Bibliotecas de terceiros (TDLib, tdlight, VLC, media3, Coil, Room…) foram tratadas como confiáveis; não foram auditadas.
- Não foi verificado se os binários das releases correspondem exatamente a este código (build reprodutível). Compilar você mesmo elimina essa dúvida.
- Revisão dirigida por padrões perigosos + leitura dos trechos relevantes; lógica de UI comum não foi lida linha a linha.
