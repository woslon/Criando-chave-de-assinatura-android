# Criando-chave-de-assinatura-android


PASSO A PASSO – GERAR KEYSTORE E CONFIGURAR NO ANDROID (React Native / Expo Prebuild)

1. GERAR A KEYSTORE (.jks)

Abra o terminal e execute:

keytool -genkeypair -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias

Preencha:
- Senha do keystore
- Nome
- Organização
- Cidade / Estado
- País (BR)

----------------------------------------

2. MOVER O ARQUIVO

Coloque o arquivo gerado em:

android/app/my-release-key.jks

----------------------------------------

3. CONFIGURAR gradle.properties

Abra:

android/gradle.properties

Adicione:

MYAPP_UPLOAD_STORE_FILE=my-release-key.jks
MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
MYAPP_UPLOAD_STORE_PASSWORD=sua_senha
MYAPP_UPLOAD_KEY_PASSWORD=sua_senha

----------------------------------------

4. CONFIGURAR build.gradle

Abra:

android/app/build.gradle

Dentro de android { ... } adicione:

signingConfigs {
    debug {
        storeFile file('debug.keystore')
        storePassword 'android'
        keyAlias 'androiddebugkey'
        keyPassword 'android'
    }

    release {
        storeFile file(MYAPP_UPLOAD_STORE_FILE)
        storePassword MYAPP_UPLOAD_STORE_PASSWORD
        keyAlias MYAPP_UPLOAD_KEY_ALIAS
        keyPassword MYAPP_UPLOAD_KEY_PASSWORD
    }
}

----------------------------------------

5. VINCULAR NO buildTypes

Ainda no build.gradle:

buildTypes {
    debug {
        signingConfig signingConfigs.debug
    }

    release {
        signingConfig signingConfigs.release
        minifyEnabled false
        shrinkResources false
    }
}

----------------------------------------

6. GERAR BUILD

No terminal:

cd android

Para APK:
./gradlew assembleRelease

Para AAB (Play Store):
./gradlew bundleRelease

----------------------------------------

7. IMPORTANTE

- NÃO subir o .jks para o Git
- Fazer backup do arquivo
- Sem essa chave você NÃO consegue atualizar o app

----------------------------------------
