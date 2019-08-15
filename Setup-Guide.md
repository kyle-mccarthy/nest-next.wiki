This guide is going to assume that yarn and node are already installed.

## Setup your directory

- `cd` to the parent directory that will contain your main project folder
- `mkdir my-project` where my-project is the name of your project
- `cd my-project`
- `yarn init -y` this creates your `package.json` while answering yes to all the interactive questions. Alternatively, you can omit the `-y` to answer the questions.

## Install Dependencies

- `yarn add @nestjs/common @nestjs/core @nestjs/platform-express nest-next next react react-dom reflect-metadata rxjs`
- `yarn add -D @types/node @types/react ts-node typescript @babel-cli @babel-core nodemon`

## Setup scripts in package.json

```json
...
"scripts": {
    "dev": "nodemon src/main.ts",
    "build:clean": "rm -rf .next",
    "build:ui": "npx next build",
    "build:server": "npx tsc --project tsconfig.server.json && npx babel .next/production-server -d .next/production-server --extensions \".js\"",
    "build": "yarn build:clean && yarn build:ui && yarn build:server",
    "start": "NODE_ENV=production node .next/production-server/main.js"
},
...
```

## Setup your config files

These files should be created in the root directory of your package (directory the package.json is in).

**babel.config.js**

```javascript
module.exports = {
  presets: ['next/babel']
};
```

**tsconfig.json**

_Note that some of these are optional, while others nextjs requires._

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "esnext",
    "jsx": "preserve",
    "strict": true,
    "pretty": true,
    "noImplicitAny": true,
    "alwaysStrict": true,
    "noImplicitReturns": true,
    "noImplicitThis": true,
    "outDir": ".next",
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "sourceMap": true,
    "skipLibCheck": true,
    "lib": [
      "es2017",
      "dom"
    ],
    "baseUrl": ".",
    "typeRoots": [
      "node_modules/@types",
      "./typings"
    ],
    "allowJs": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "resolveJsonModule": true,
    "isolatedModules": true
  },
  "include": [
    "./pages/**/*",
    "./src/**/*",
    "./ui/**/*"
  ],
  "exclude": [
    "node_modules"
  ]
}
```

**tsconfig.server.json**

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": ".next/production-server",
    "declaration": true,
    "target": "es6",
    "module": "commonjs",
    "moduleResolution": "node",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "isolatedModules": false,
    "noEmit": false,
    "allowJs": false
  },
  "include": ["./src/**/*"],
  "exclude": ["node_modules"]
}
```

**nodemon.json**

```
{
  "watch": ["src/**/*"],
  "ext": "ts,tsx",
  "execMap": {
    "ts": "ts-node --project tsconfig.server.json"
  }
}
```

## Setup directories where your source code will live

- `mkdir src`
- `mkdir -p pages/views`
- `mkdir ui` (this is technically optional but it imo it helps to keep the pages separate from your components and other ui things)

## Setup the initial basic source files

**src/main.ts**

```typescript
import { NestFactory } from '@nestjs/core';
import { RenderModule } from 'nest-next';
import Next from 'next';
import 'reflect-metadata';
import { AppModule } from './application.module';

async function bootstrap() {
  const dev = process.env.NODE_ENV !== 'production';
  const app = Next({ dev });

  await app.prepare();

  const server = await NestFactory.create(AppModule);

  const renderer = server.get(RenderModule);
  renderer.register(server, app);

  await server.listen(3000);
}

bootstrap();
```

**src/application.module.ts**

```typescript
import { Module } from '@nestjs/common';
import { RenderModule } from 'nest-next';
import { AppController } from './app.controller';

@Module({
  imports: [RenderModule],
  controllers: [AppController]
})
export class AppModule {}
```

**src/app.controller.ts**

```typescript
import { Controller, Get, Query, Render } from '@nestjs/common';

@Controller()
export class AppController {
  @Render('Index')
  @Get()
  public index(@Query('name') name?: string) {
    return { name };
  }
}
```

**pages/views/Index.tsx**

```typescript
import * as React from 'react';
import { NextPage, NextPageContext } from 'next';

interface Props {
  query: { name?: string };
}

const Index: NextPage<Props> = ({ query }) => {
  const greetName = query.name ? query.name : 'World';
  return <div>Hello, {greetName}!</div>;
};

Index.getInitialProps = async (ctx: NextPageContext) => {
  const { query } = ctx;
  return { query };
};

export default Index;
```

## Done!

You are now ready to start developing with nest and next. Running `yarn dev` will give you automatic reload on code changes. Changes to the server files will result it a total reload, but changes to the react/ui/next files will use HMR since next comes built in with in thanks to webpack.

I highly recommend using a linter as well as a code formatter. Take a look at tslint and prettier, they work really well with this setup.