# MCP+Ollama集成实践

## 简介
    本项目测试环境为Ubuntu 20.04，基于MCP+Ollama集成的，请参考[MCP+Ollama集成实践](https://github.com/Open-MCP/MCP-Ollama)，主要目的是为了熟悉主控程序的相关流程，为后续部署与实现deepresearch做准备。

## 激活虚拟环境
```shell
   source .venv/bin/activate 
```

## 在ollama中部署一个大模型（以gemma3为例）
```shell
   ollama run gemma3
```
   模型启动成功后，会返回一个模型ID，该ID为模型唯一标识符，后续调用模型时需要使用此ID，可以在当前的界面与模型对话体验

## 运行 MCP 服务器（新建终端）
    uv run python server.py

## 运行客户端（新建终端）
    python client.py

## 一些其他问题
client.py文件有如下代码：

```python
    client = Client(
      host='http://127.0.0.1:11434',
      headers={'x-some-header': 'some-value'}
    )

```
    
