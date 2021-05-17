## [Авторизация](https://docs.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-npm-for-use-with-github-packages#authenticating-to-github-packages)

Когда включена 2хфакторная авторизация нет возможности войти по логину-паролю и нужно входить по токену:

### [Авторизация с помощью GITHUB_TOKEN](https://docs.github.com/en/actions/configuring-and-managing-workflows/authenticating-with-the-github_token)

1. [Создать GITHUB_TOKEN](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token)
2. Добавить в `~/.npmrc`: 

   ```
   //npm.pkg.github.com/:_authToken=GITHUB_TOKEN
   ```