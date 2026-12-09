# DeepLX Serverless

<p align="center">
<a href="https://github.com/guobao2333/DeepLX-Serverless"><img alt="Repository" src="https://img.shields.io/badge/Github-%230A0A0A.svg?&style=flat-square&logo=Github&logoColor=white"/></a>
</p>

***本项目并非DeepL官方产品，亦与其无任何从属关系***。

DeepLX Serverless是一个基于DeepL网页版且无需账号及令牌的轻量化翻译端口，完全使用JavaScript编写代码，这意味着您无需重新编译或打包，只需要安装依赖包即可开始运行！

**本项目正在尝试支持大多数平台及运行时，目前已通过重构迁移到Hono框架实现这一点，这让我们省了很多事。**  
过去的代码过于依赖 Node 运行时，这样的代码想要在譬如 Cloudflare Workers 中运行是很困难的，同时由于为了追求轻量化，近期的版本正在逐步移除依赖改用原生的 Web 标准 API，Hono框架更是助力了这一想法。

## Prerequisites | 前置条件
借助Hono这个强大的框架，我们的代码得以运行在全平台，因此您无需局限于单一运行时。  
不过为了部署即启动，还需要做许多的适配工作，虽然已经可以全平台运行了，但目前我们只支持/测试了 `Node`/`Bun`/`Deno`

- JavaScript Runtimes (E.g. `Node`/`Bun`/`Deno`/...)
- (可选) 拥有[Vercel](https://vercel.com)的账号

### Deploy | 部署

[![Deploy](https://vercel.com/button) with Vercel](https://vercel.com/new/clone?repository-url=https://github.com/guobao2333/DeepLX-Serverless)

```bash
git clone https://github.com/guobao2333/DeepLX-Serverless
cd DeepLX-Serverless
```
| 平台 | 安装 | 运行 |
| :---: | :---: | :---: |
| Node | `npm install` | `npm run start:node` |
| Bun | `bun install` | `bun run start:bun` |
| Deno | - | `deno task start:deno` |


配置可编辑`.env`或者提供启动参数来修改。

### Docker | 容器部署

🐳预构建：
```bash
docker run -d -p 6119:6119 ghcr.io/guobao2333/deeplx-serverless
```

自行构建：
```bash
docker build -t deeplxs .
docker run -d -p 6119:6119 deeplxs
```

### Startup Parameters | 启动参数
> [!important]
> 启动参数会覆盖`.env`

有时你可能想在启动服务时添加参数。  
比如使用`-c`参数来允许所有跨域请求：
```bash
npm run start -- -c
```

或者换个端口号：
```bash
npm run start -- -p6666
```

> [!note]
> 💡使用`-h`选项获取所有参数。

## How To Use | 如何使用

* 详细调用参数请查看[项目Wiki](https://github.com/guobao2333/DeepLX-Serverless/wiki)。

### Http Call | 网络请求

```bash
curl -X POST 'http://localhost:6119/translate' -H 'Content-Type: application/json' -d '{"text": "你好，世界！", "source_lang": "zh", "target_lang": "en"}'
```

### Internal Call | 集成使用

运行`npm test`来测试翻译接口。还可以集成到你的项目中来使用DeepL翻译服务。

`translate.js`是独立模块，不依赖`server.js`工作。

简单的示例：
```javascript
import { translate } from './src/translate.js';

translate('how are you?', 'en', 'zh', false)
  .then(result => console.log(result))
  .catch(err => console.error(err));
```

## Star History | 收藏趋势

<a href="https://star-history.com/#guobao2333/DeepLX-Serverless&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=guobao2333/DeepLX-Serverless&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=guobao2333/DeepLX-Serverless&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=guobao2333/DeepLX-Serverless&type=Date" />
 </picture>
</a>

## Contribute | 贡献
1. 获取`main`分支的代码
2. 提交你的更改并描述提交内容
3. 创建一个`Pull Requests`

如果你是第一次贡献，那么请查看[《如何为开源做贡献》](https://opensource.guide/how-to-contribute/)

## Thanks | 感谢

它们是本项目的根本，没有它们就没有本项目。

1. [OwO-Network/DeepLX](https://github.com/OwO-Network/DeepLX)
2. [LegendLeo/deeplx-serverless](https://github.com/LegendLeo/deeplx-serverless)
3. [bropines/Deeplx-vercel](https://github.com/bropines/Deeplx-vercel)

## License | 开源协议
[MIT License](./LICENSE)

## Disclaimer | 免责声明
**本项目并非DeepL官方产品，也不会获得其认可**。

*DeepL* 一词仅用于告知使用者本项目使用且依赖的上游服务商。

请勿滥用或依赖本项目，由使用者不当使用造成的任何问题请自行承担，如您拒绝则应立即停止使用本项目，维护者不会为可用性做任何担保，且有权拒绝任何不合理要求。

本项目基于DeepL网页端开发，接口协议的任何变动都可能会导致罢工。如果您有大量内容需要翻译或需要高质量翻译，请使用[DeepL官方API服务](https://developers.deepl.com/docs/getting-started/quickstart)，DeepLXS始终受到DeepL网页端政策限制。
