# GTokenTool 多机制代币智能合约开源仓库
配套一站式发币工具官网：https://gtokentool.com

## 🎯 仓库核心用途
本仓库开源释放 **GTokenTool 平台全系列 Solana 代币底层合约源码**，覆盖市面主流代币经济模型，所有源码均为平台线上工具正在使用的原生合约。
无需自己编写、审计、编译合约，搭配 GTokenTool 可视化后台，1分钟完成代币部署、参数配置、市值运营全流程。

## 📁 仓库合约源码清单（平台原生在用）
<table data-view="cards">
<tbody>
<tr>
<td><strong>314.sol</strong></td>
<td>314分层税务代币合约，自定义买卖税率、营销/分红资金分配逻辑</td>
</tr>
<tr>
<td><strong>LP分红.sol</strong></td>
<td>LP流动性分红合约，自动按LP持仓比例分发交易税收收益</td>
</tr>
<tr>
<td><strong>NFT.sol</strong></td>
<td>标准SPL-NFT铸造、发行、权限管理基础合约</td>
</tr>
<tr>
<td><strong>NFT分红.sol</strong></td>
<td>NFT持币分红合约，持有指定NFT即可瓜分代币交易税费</td>
</tr>
<tr>
<td><strong>复利代币.sol</strong></td>
<td>自动复利生息代币，持仓代币持续复利滚存收益</td>
</tr>
<tr>
<td><strong>持币分红.sol</strong></td>
<td>通用持币分红合约，所有代币持有者按持仓占比瓜分交易税收</td>
</tr>
<tr>
<td><strong>标准代币.sol</strong></td>
<td>纯净无税标准SPL代币，极简基础发币底层逻辑</td>
</tr>
<tr>
<td><strong>营销回流模式.sol</strong></td>
<td>营销回流代币合约，交易税收自动回流营销钱包/流动性池</td>
</tr>
</tbody>
</table>

## ⚡ 为什么选择 GTokenTool 配套工具？
源码仅为底层合约，手动部署、调试、运维门槛极高，平台可视化工具一站式解决全部痛点：
### 1. 多链全生态发币工具
支持 Solana / BSC / TON / Sui / Tron 五大公链，一套工具覆盖多链发币需求
### 2. 代币全生命周期管理
一键发币、代币克隆、合约安全审计、代币快照、权限管理、批量销毁铸造
### 3. 市值做市自动化机器人
Jup/Raydium/Pump 多平台做市机器人，批量建仓、刷交易量、拉持币地址、清仓换仓
### 4. 资金&钱包批量工具
批量创建钱包、批量转账SOL/代币、多对多转账、资金归集、SOL中转隐匿转账
### 5. 流动性与锁仓工具
一键建池、批量移除流动性、LP燃烧、代币/LP永久/限时锁仓
### 6. 空投&防机器人风控
跟卖机器人、自动/便捷冻结恶意账号、定向隐秘买入、批量空投分发

完整功能明细：[GTokenTool功能总览.md](https://github.com/Gtokentool/GTokenTool/blob/main/README.md)

## 🚀 两种使用方案
### 方案1：纯技术开发者（本地编译部署）
适合懂 Anchor / Solana 开发人员，可自由修改合约逻辑、自定义参数

环境要求：Anchor 0.29+、Solana CLI、Rust
```bash
anchor build
anchor deploy
```

### 方案 2：普通项目方（推荐，零代码一键部署）
无需写代码、不用配置开发环境，打开官网可视化面板，选择本仓库对应合约模板，填参数直接上链部署：

👉🏻直达Solana发币页面：https://sol.gtokentool.com/zh-CN/Token/createToken

👉🏻直达EVM多链发币页面：https://www.gtokentool.com/tokenfactory

## 📢 官方社群与渠道
- 官网入口：https://gtokentool.com
- Telegram 官方交流群：https://t.me/gtokentool
- Twitter (X) 实时更新工具新功能：https://x.com/GTokenTool
- 完整图文操作文档：https://docs.gtokentool.com/
- YouTube 视频实操教程：https://www.youtube.com/@GTokenTool

## ⚠️ 免责 & 风险提示
- 本仓库合约源码仅作技术学习、开发参考，所有线上代币部署行为请自行做好合约审计；
- GTokenTool 工具仅提供合约部署、链上交互服务，不构成任何投资、发币盈利建议；
- 虚拟货币交易存在极大价格波动与政策风险，请遵守所在地区法律法规，谨慎操作；
- 因私自修改合约、违规发币产生的一切资产损失、法律责任，均由使用者自行承担。
