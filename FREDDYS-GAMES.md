# Freddy’s Games (Android / Android TV)

Frontend de emulação para Android e TV box, baseado no **Lemuroid** (https://github.com/Swordfish90/Lemuroid),
de Swordfish90, licenciado sob a **GNU GPL v3** (arquivo `COPYING`). Esta versão foi **modificada**.

## O que já foi alterado nesta versão
- Nome do app: Freddy’s Games (`lemuroid_name` em `lemuroid-app/build.gradle.kts`).
- Identificador do app: `com.freddysgames.emulador` (o pacote interno do código, `com.swordfish.lemuroid`, não foi mexido).
- Ícone, ícone redondo, ícone monocromático e banner da TV com a marca.
- Tela **Sobre e créditos** (celular e TV) com o crédito ao criador e o link do código-fonte.
- Assinatura de release com a **sua** chave (variáveis abaixo); a chave pública do projeto original foi removida.

## Antes de publicar (obrigatório pela GPL)
1. Coloque o endereço do seu repositório público em `about_source_url`
   (`lemuroid-app/src/main/res/values/strings.xml`). Hoje está `https://github.com/YOUR-USER/YOUR-REPOSITORY`.
2. Publique o código-fonte desta versão nesse endereço, mantendo a licença GPL v3 e o arquivo `COPYING`.
3. Não apague os avisos de copyright dos arquivos.

## Como compilar (Android Studio)
1. Instale o Android Studio (JDK 17 vem junto).
2. Abra esta pasta. Deixe o Gradle sincronizar (precisa de internet).
3. Escolha a variante de build, por exemplo `freeBundleDebug` (cores dentro do APK) para testar.
4. `Build > Build APK(s)`.

## Assinar o APK de release com a sua chave
Crie uma chave uma única vez e **guarde o arquivo e as senhas em lugar seguro**: se perder, não consegue mais
atualizar quem já instalou.

    keytool -genkeypair -v -keystore freddys.jks -alias freddys -keyalg RSA -keysize 2048 -validity 10000

Depois, antes de compilar, defina:

    FG_KEYSTORE=/caminho/freddys.jks
    FG_KEYSTORE_PASSWORD=...
    FG_KEY_ALIAS=freddys
    FG_KEY_PASSWORD=...

Sem essas variáveis o build usa a chave de debug (serve para testar; não use em versão que você vai atualizar).

## Ainda não feito (próximas etapas)
- Atualizador dentro do app (servidor seu + conferência de hash).
- Assistente de primeira abertura.
- Perfis automáticos para controles Xbox/PlayStation.
- Detecção de aparelho fraco (esconder consoles pesados) e compilação para 32 e 64 bits.
