# Claude Code CLI Kullanım Örnekleri

Bu proje, Claude Code CLI aracını lokal ortamda nasıl kullanabileceğinizi gösteren örnek bir projedir.

## Proje Yapısı

| Dosya | Açıklama |
|-------|----------|
| `first.py` | LangChain ile tool tanımlama ve Claude API üzerinden çağırma örneği |
| `first_with_cli.py` | Claude CLI (`claude.cmd`) üzerinden `subprocess` ile prompt gönderme örneği |

## Kurulum

### Python

```bash
pip install langchain langchain-anthropic
```

### Claude CLI

Claude Code CLI'ın sisteminizde kurulu ve PATH'e eklenmiş olması gerekir.

```bash
npm install -g @anthropic-ai/claude-code
```

## Çalıştırma

```bash
python first.py
```

```bash
python first_with_cli.py
```

## Örnekler

### 1. LangChain ile Tool Kullanımı (`first.py`)

- `@tool` dekoratörü ile araç tanımlama (multiply, add, divide)
- Claude modeline araçları bağlama (`model.bind_tools`)
- Doğal dil ile model çağırma

### 2. CLI Üzerinden Çağırma (`first_with_cli.py`)

- `subprocess` ile Claude CLI'ı (`claude.cmd`) çağırma
- `-p` flag'i ile pipe modunda prompt gönderme
- `--output-format text` ile düz metin çıktı alma
