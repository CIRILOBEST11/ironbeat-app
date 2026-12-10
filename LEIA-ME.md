# IronBeat: gerar o APK pelo GitHub

1. Descompacte este ZIP e crie uma conta em github.com (grátis).
2. Crie um repositório novo, público, chamado ironbeat.
3. Em "Add file > Upload files", envie o conteúdo da pasta: www, package.json, capacitor.config.json, .gitignore e build.yml. Clique em "Commit changes".
4. Em "Add file > Create new file", digite o nome .github/workflows/build.yml (as barras criam as pastas), cole o conteúdo do arquivo build.yml e faça o commit. Se a pasta .github já tiver subido no passo 3, pule este passo.
5. Abra a aba "Actions" e espere o "Build APK" ficar verde (uns 5 a 10 minutos).
6. Na página inicial do repositório, abra "Releases" (lado direito) e baixe o app-debug.apk pelo celular.
7. Abra o arquivo e permita instalar de fontes desconhecidas quando o Android pedir. O Play Protect pode avisar, pois o app não vem da loja.

Para atualizar o app, troque o www/index.html no repositório: um novo APK é gerado sozinho.
