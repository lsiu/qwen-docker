Docker based of https://github.com/QwenLM/qwen-code/blob/main/Dockerfile without building cli package from scratch.
Added `RUN ln -s /home/node/.qwen /root/.qwen` to fix issue around `qwen -s`, based off gemini-cli, expect start as user `node`. See https://selfprofessednerd.blogspot.com/2026/02/qwen-code-cli-sandbox-bug.html

# build
```ps1
docker build --build-arg CLI_VERSION_ARG=0.10.4 -t lsiu/qwen-code .
```

# run
```ps1
$env:GEMINI_SANDBOX_IMAGE=lsiu/qwen-code:latest
qwen -s
```