# vLLM Quickstart (AutoDL + 5090)

## 1. Install vLLM

```bash
pip install vllm==0.8.5
```

## 2. Start the server

```bash
vllm serve Qwen/Qwen2.5-3B-Instruct --max-model-len 4096
```

Wait until you see `Uvicorn running on http://0.0.0.0:8000` — that means it's ready.

## 3. Open another terminal, send a request

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen2.5-3B-Instruct",
    "messages": [{"role": "user", "content": "Hello, who are you?"}]
  }'
```

## 4. Fire 100 concurrent requests (the key experiment)

```bash
pip install aiohttp

python3 -c "
import aiohttp, asyncio, json, time

async def send(session, i):
    data = {
        'model': 'Qwen/Qwen2.5-3B-Instruct',
        'messages': [{'role': 'user', 'content': f'Describe the number {i} in one sentence'}],
        'max_tokens': 50
    }
    async with session.post('http://localhost:8000/v1/chat/completions',
                            json=data) as r:
        res = await r.json()
        return i, res['choices'][0]['message']['content']

async def main():
    start = time.time()
    async with aiohttp.ClientSession() as s:
        tasks = [send(s, i) for i in range(100)]
        results = await asyncio.gather(*tasks)
    elapsed = time.time() - start
    print(f'100 requests done in {elapsed:.1f}s')
    for i, text in results[:5]:
        print(f'  #{i}: {text[:40]}...')

asyncio.run(main())
"
```

This is the key step: watch how vLLM handles 100 requests at once — scheduling, memory allocation, throughput.

## Troubleshooting

- **Download stuck**: Ctrl+C and re-run step 2
- **assertion_error**: make sure you installed `vllm==0.8.5`
