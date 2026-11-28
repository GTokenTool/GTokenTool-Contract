# GTokenTool 代币合约源码（Solidity / EVM）

GTokenTool 发币工具使用的 EVM 代币合约模板，覆盖主流代币经济模型。全部为 Solidity 源码，可部署到 BNB Chain、Ethereum、Base 等 EVM 兼容链。

> 本仓库**不包含 Solana 合约**。Solana 代币请用平台工具直接创建（见「平台入口」）。Solana 合约是 Rust 程序，与本仓库的 Solidity 源码不通用。

## 合约清单

| 文件 | 标准 | 说明 |
|---|---|---|
| `标准代币.sol` | ERC-20 | 无税标准代币，最简发币逻辑 |
| `314.sol` | ERC-20 | 314 分层税务代币，自定义买卖税率与营销 / 分红资金分配 |
| `营销回流模式.sol` | ERC-20 | 交易税自动回流营销钱包 / 流动性池 |
| `持币分红.sol` | ERC-20 | 持币者按持仓占比分交易税 |
| `LP分红.sol` | ERC-20 | 按 LP 持仓占比分交易税 |
| `复利代币.sol` | ERC-20 | 持仓自动复利 |
| `NFT.sol` | ERC-721 | NFT 铸造、发行、权限管理 |
| `NFT分红.sol` | ERC-20 + ERC-721 | 持有指定 NFT 即可瓜分代币交易税 |

## 编译

- 语言：Solidity
- 推荐编译器：**0.8.6**（合约 pragma 为 `^0.8.0` 与 `=0.8.6`）
- 本仓库暂未附带自动化测试

**方式 A：Remix（最快）**

1. 打开 https://remix.ethereum.org
2. 新建文件，粘贴合约源码
3. 左侧 Compiler 选 `0.8.6`
4. 点 Compile

**方式 B：Hardhat**

```bash
npm init -y
npm i -D hardhat
npx hardhat init
# hardhat.config.js 中设置 solidity: "0.8.6"
npx hardhat compile
```

**方式 C：solc**

```bash
npx solc@0.8.6 --bin --abi 标准代币.sol
```

## 部署

- 常见目标链：BNB Chain（BEP-20，兼容 ERC-20）、Ethereum、Base、Arbitrum、Polygon、X Layer
- 用 Remix + MetaMask，或 Hardhat 脚本部署
- 部署后请在区块浏览器验证源码（Etherscan / BscScan / Basescan 等）
- 平台创建的代币，可在 [代币管理](https://www.gtokentool.com/managetokens) 查看合约地址

## 平台入口（零代码）

- BNB Chain / EVM 一键发币：https://www.gtokentool.com/tokenfactory
- Solana 一键发币（平台工具，源码不在本仓库）：https://sol.gtokentool.com/

## 平台支持范围

平台工具覆盖 BNB Chain、Ethereum、Base、Arbitrum One、Polygon、X Layer 等 EVM 链，以及 Solana。**本仓库只提供 EVM 合约源码。**

## 审计与风险

- 未提供第三方审计报告；源码公开供审阅，部署前请自行审计
- 合约用于技术学习与部署参考；因修改合约或违规发币产生的资产损失与法律责任由使用者承担
- 本仓库内容不构成投资建议

## 官方渠道

- 官网：https://www.gtokentool.com/
- 文档：https://docs.gtokentool.com/
- Telegram 中文：https://t.me/gtokentool
- Telegram 全球：https://t.me/GToken_EN
- X：https://x.com/gtokentool
- YouTube：https://www.youtube.com/@GTokenTool

## License

源码可见，供审阅与学习。未经 GTokenTool 书面授权，不得商用或再分发。
