# scnet-agent-skills

SCNet 的 Agent Skills 集合，每个子目录包含一个可独立发布到 ClawHub、OpenClaw、Codex、WorkBuddy等众多Agent中成为技能。

> **⚠️ 隐私与安全提示**
>
> `scnet-agent-skills` 项目中的所有skills需要调用第三方 SCNet 服务（默认 `https://api.scnet.cn`）的识别技能。
> 使用过程中，用户指定的图片、PDF、Office 文件会被上传至 SCNET 服务器进行处理。
> 上传的文件可能包含身份证、银行卡、护照、发票、医疗记录等敏感个人信息。
> 使用前请确保：
> 1. 您拥有该文件的合法处理权限；
> 2. 您理解并同意 SCNet 服务方的数据处理与隐私政策；
> 3. 不要将包含他人敏感信息的文件在未经授权的情况下上传。
>
> 技能会在用户家目录建立`.scnet-agent-files`文件目录用户临时保存识别结果。
