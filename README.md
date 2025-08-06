# Claude Code Provider Switcher for Windows
#制作：solos
#来源：用了好几个类似的软件，有些是在其他系统，有些是我个人水平不行没用明白，所以干脆自己制作了这个批处理文件，原则上不再维护，有需要自行更改
## 快速开始

### 1. 安装
确保已安装 Claude Code：
```cmd
npm install -g @anthropic-ai/claude-code
```

### 2. 使用
1. 双击运行 `claude-word-switch.bat`
2. 选择提供商（输入数字）
3. 输入API密钥（如果需要）
4. 确认配置应用

### 3. 配置文件
配置文件 `providers.conf` 会自动创建在".claude-providers"目录下：
YOUR-KEY就是对应模型你自己的key，别问我，自己找

```
# Claude Code Providers
qwen=https://dashscope.aliyuncs.com/api/v2/apps/claude-code-proxy=YOUR-KEY=Aliyun Qwen
k2=https://api.moonshot.cn/anthropic=YOUR-KEY=Moonshot AI
glm=https://open.bigmodel.cn/api/anthropic=YOUR-KEY=Zhipu GLM
```

### 4. 获取API密钥
- **阿里云Qwen**: https://dashscope.console.aliyun.com/
- **Moonshot K2**: https://platform.moonshot.cn/
- **智谱GLM**: https://open.bigmodel.cn/
- **DeepSeek**: https://platform.deepseek.com/

### 5. 测试配置
运行后，使用以下命令测试：
```cmd
claude --version
```

## 故障排除
- 确保配置文件的目录存在于当前目录
- 检查API密钥是否正确
- 确认网络连接正常