
# Welcome to the `🌒 Luna` wiki!

## 🚀 Motivations

> `🌒 Luna` is a `React Native` boilerplate with minimal configuration so your app can run on `Android`, `IOS` and `Web` concurrently. It was designed to encourage React Native developers to pursue such multi-platform apps without wasting too much time on the setup, while allowing them to choose the tech stacks they wish to continue with.

## ⭐️ Features
### [React Native Web](https://necolas.github.io/react-native-web/)

> Running React Native on web would not be possible without `react-native-web` and we thank its contributors for doing such a great job, however their documentation mainly shows you how to add React Native to a web project, when in fact, it's actually easier to bring the web into a React Native project!

> For demonstration purposes, you can follow [this tutorial by Aurelio Merenda](https://aureliomerenda.medium.com/create-a-native-web-app-with-react-native-web-419acac86b82). However, later in development you might need to access webpack configuration. In order to do so without ejecting, `🌒 Luna` is using [react-app-rewired](https://github.com/timarney/react-app-rewired) and [customize-cra (customize create-react-app)](https://github.com/arackaf/customize-cra).

### [React Navigation](https://reactnavigation.org/) and [React Native Vector Icons](https://github.com/oblador/react-native-vector-icons)

> I chose to also integrate those two libraries because they are the recommended libraries to use on the web. Users have reported that they had difficulties in integrating `react-native-vector-icons` for the web so I thought it would be a plus to our boilerplate.

### [TypeScript](https://www.typescriptlang.org/)
> TypeScript is a strongly typed programming language that builds on JavaScript, giving you better tooling at any scale, that's why I chose to build `🌒 Luna` starting from [react-native-template-typescript](https://github.com/react-native-community/react-native-template-typescript)

<details>
 <summary>Absolute modules</summary>
  
> ![Absolute modules](https://miro.medium.com/max/2000/0*1yJwWYZ17sgt3MmI.png)
Source: https://medium.com/weekly-webtips/absolute-imports-and-module-path-aliases-are-a-game-changer-1f89ee798fb5

Setting the `baseUrl: 'src'` in the `compilerOptions` from `tsconfig.json` won't be enough for React Native. We will need to add a `package.json` file with a `name` property to each folder from `src` we're trying to turn into an absolute module. 

Example:
```javascript
{
  "name": [folder name],
  "private": true
}
```
BONUS: Add a `main` property to resolve to another file other than `index.ts`
```javascript
{
  "name": [folder name],
  "private": true
  "main": [file path within folder]
}
```
</details>

<details>
 <summary>Type Roots</summary>
  
> By default all visible ”`@types`” packages are included in your compilation. Packages in `node_modules/@types` of any enclosing folder are considered visible. For example, that means packages within `./node_modules/@types/`, `../node_modules/@types/`, `../../node_modules/@types/`, and so on.

If `typeRoots` is specified, only packages under `typeRoots` will be included. For example:

```javascript
{
  "compilerOptions": {
    "typeRoots": ["./typings", "./vendor/types"]
  }
}
```
This config file will include all packages under `./typings` and `./vendor/types`, and no packages from `./node_modules/@types`. All paths are relative to the `tsconfig.json`.
</details>
More information: https://www.typescriptlang.org/tsconfig