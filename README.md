# ernie4.5-0.3B-部署教程-4090
1.设备：nvidia 4090 Driver 570.133.0 CUDA Version：12.8
2.官方文档：https://aistudio.baidu.com/modelsdetail/30656/intro
  给出了推理代码：
  python -m fastdeploy.entrypoints.openai.api_server \
 --model baidu/ERNIE-4.5-0.3B-Paddle \
 --port 8180 \
 --metrics-port 8181 \
 --engine-worker-queue-port 8182 \
 --max-model-len 32768 \
 --max-num-seqs 32
 但需要先安装FastDeploy
3.FastDeploy官方安装教程（nvidia）：https://github.com/PaddlePaddle/FastDeploy/blob/develop/docs/get_started/installation/nvidia_gpu.md
  官方提供了4种方法，我们使用第一种：
  1. 预建 Docker 安装（推荐）
  官方提供的预编译fastdeploy-gpu镜像只支持 SM80/SM90 架构的 GPU（例如 H800/A800），RTX 4090（SM89）需要在容器内重新编译或重新安装fastdeploy
    1）拉取预构建镜像：docker pull ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/fastdeploy-cuda-12.6:2.1.1
      报错：permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock
      修改：sudo docker pull ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/fastdeploy-cuda-12.6:2.1.1  # 用sudo运行 解决权限问题
      输出：Digest: sha256:73b14675045e4d10b16d6f84a8d7eb12e014836832dd05569c597b229ffc6e32
            Status: Downloaded newer image for ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/fastdeploy-cuda-12.6:2.1.1
            ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/fastdeploy-cuda-12.6:2.1.1
    2）创建容器：
    docker run --gpus all -it --name fastdeploy \
    -v $(pwd):/workspace \
    ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/fastdeploy-cuda-12.6:2.1.1 \
    /bin/bash
    报错：nvidia-container-cli: initialization error: load library failed: libnvidia-ml.so.1: cannot open shared object file
    重点错误：libnvidia-ml.so.1: cannot open shared object file  # NVIDIA Container Toolkit 未安装/未配置
    排除错误：sudo docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu22.04 nvidia-smi  # 检测 GPU 驱动 & Docker 配置是否正常
    查看ubuntu版本：cat /etc/os-release
    输出：PRETTY_NAME="Ubuntu 22.04.3 LTS"
          NAME="Ubuntu"
          VERSION_ID="22.04"
    ***到这一步我感觉使用docker太麻烦了，想先尝试使用别的方法***
    3）在容器内重新安装FastDeploy
    git clone https://github.com/PaddlePaddle/FastDeploy.git
    cd FastDeploy
    mkdir build && cd build
    
    cmake .. \
        -DENABLE_CUDA=ON \
        -DCMAKE_BUILD_TYPE=Release \
        -DCUDA_ARCH_NAME=Manual \
        -DCUDA_ARCH_BIN=89
    
    make -j$(nproc)
    make install
    4）验证安装
    import fastdeploy as fd
    print(fd.get_version())
  ***第二种方法***
  2. 预建 Pip 安装
  首先安装paddlepaddle-gpu。有关详细说明，请参阅 PaddlePaddle 安装
  python -m pip install paddlepaddle-gpu==3.1.1 -i https://www.paddlepaddle.org.cn/packages/stable/cu126/
  输出：Requirement already satisfied *n
  然后安装 fastdeploy。不要从 PyPI 安装。对于 SM86/89 架构 GPU（例如 A10/4090/L20/L40），请改用以下方法： 
  # Install stable release
  python -m pip install fastdeploy-gpu -i https://www.paddlepaddle.org.cn/packages/stable/fastdeploy-gpu-86_89/ --extra-index-url https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple 
  输出：Requirement already satisfied *n #到这一步FastDeploy就安装好了
  # Install latest Nightly build
  python -m pip install fastdeploy-gpu -i https://www.paddlepaddle.org.cn/packages/nightly/fastdeploy-gpu-86_89/ --extra-index-url https://mirrors.tuna.tsinghua.edu.cn/pypi/web/simple

  * 检查环境的方法
    import paddle
    from paddle.jit.marker import unified
    # Verify GPU availability
    paddle.utils.run_check()


4.直接运行推理代码
python -m fastdeploy.entrypoints.openai.api_server \
  --model /home/server/project/baidu-0.3B或/home/server/project/baiduERNIE-4.5-0.3B-Base-Paddle \
  --port 8180 \
  --metrics-port 8181 \
  --engine-worker-queue-port 8182 \
  --max-model-len 32768 \
  --max-num-seqs 32
  输出：/home/server/anaconda3/envs/baidu2/lib/python3.10/site-packages/paddle/utils/cpp_extension/extension_utils.py:717: UserWarning: No ccache found. Please be aware that recompiling all source files may be required. You can download and install ccache from: https://github.com/ccache/ccache/blob/master/doc/INSTALL.md
  warnings.warn(warning_message)
[2025-09-05 11:08:56,124] [    INFO] - Using download source: huggingface
[2025-09-05 11:08:56,124] [    INFO] - Loading configuration file /home/server/project/baidu-0.3B/config.json
[2025-09-05 11:08:56,124] [ WARNING] - You are using a model of type ernie4_5 to instantiate a model of type . This is not supported for all configurations of models and can yield errors.
[2025-09-05 11:08:57,786] [    INFO] - Using download source: huggingface
[2025-09-05 11:08:57,787] [    INFO] - Loading configuration file /home/server/project/baidu-0.3B/config.json
[2025-09-05 11:08:57,788] [ WARNING] - You are using a model of type ernie4_5 to instantiate a model of type . This is not supported for all configurations of models and can yield errors.
None of PyTorch, TensorFlow >= 2.0, or Flax have been found. Models won't be available and only tokenizers, configuration and file/data utilities can be used.
/home/server/anaconda3/envs/baidu2/lib/python3.10/site-packages/_distutils_hack/__init__.py:30: UserWarning: Setuptools is replacing distutils. Support for replacing an already imported distutils is deprecated. In the future, this condition will fail. Register concerns at https://github.com/pypa/setuptools/issues/new?template=distutils-deprecation.yml
  warnings.warn(
[2025-09-05 11:08:58,709] [    INFO] - Using download source: huggingface
[2025-09-05 11:08:58,709] [    INFO] - Loading configuration file /home/server/project/baidu-0.3B/generation_config.json
/home/server/anaconda3/envs/baidu2/lib/python3.10/site-packages/paddleformers/generation/configuration_utils.py:250: UserWarning: using greedy search strategy. However, `temperature` is set to `0.8` -- this flag is only used in sample-based generation modes. You should set `decode_strategy="greedy_search" ` or unset `temperature`. This was detected when initializing the generation config instance, which means the corresponding file may hold incorrect parameterization and should be fixed.
  warnings.warn(
/home/server/anaconda3/envs/baidu2/lib/python3.10/site-packages/paddleformers/generation/configuration_utils.py:255: UserWarning: using greedy search strategy. However, `top_p` is set to `0.8` -- this flag is only used in sample-based generation modes. You should set `decode_strategy="greedy_search" ` or unset `top_p`. This was detected when initializing the generation config instance, which means the corresponding file may hold incorrect parameterization and should be fixed.
  warnings.warn(
[2025-09-05 11:08:58,710] [ WARNING] - PretrainedTokenizer will be deprecated and removed in the next major release. Please migrate to Hugging Face's transformers.PreTrainedTokenizer. Checkout paddleformers/transformers/qwen/tokenizer.py for an example: use class QWenTokenizer(PaddleTokenizerMixin, hf.PreTrainedTokenizer) to support multisource download and Paddle tokenizer operations.
INFO     2025-09-05 11:09:02,842 16560 engine.py[line:215] Waiting for worker processes to be ready...
Loading Weights: 100%|████████████████████████████████████████████████████████████████████████████████████████| 100/100 [00:07<00:00, 13.29it/s]
Loading Layers: 100%|█████████████████████████████████████████████████████████████████████████████████████████| 100/100 [00:01<00:00, 97.82it/s]
INFO     2025-09-05 11:09:17,406 16560 engine.py[line:260] Worker processes are launched with 19.621331453323364 seconds.
INFO     2025-09-05 11:09:17,407 16560 api_server.py[line:99] Launching metrics service at http://0.0.0.0:8181/metrics
INFO     2025-09-05 11:09:17,407 16560 api_server.py[line:100] Launching chat completion service at http://0.0.0.0:8180/v1/chat/completions
INFO     2025-09-05 11:09:17,407 16560 api_server.py[line:101] Launching completion service at http://0.0.0.0:8180/v1/completions
INFO:     Started server process [16560]
INFO:     Waiting for application startup.
[2025-09-05 11:09:18,433] [    INFO] - Using download source: huggingface
[2025-09-05 11:09:18,434] [    INFO] - Loading configuration file /home/server/project/baidu-0.3B/config.json
[2025-09-05 11:09:18,434] [ WARNING] - You are using a model of type ernie4_5 to instantiate a model of type . This is not supported for all configurations of models and can yield errors.
[2025-09-05 11:09:18,435] [    INFO] - Using download source: huggingface
[2025-09-05 11:09:18,436] [    INFO] - Loading configuration file /home/server/project/baidu-0.3B/generation_config.json
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8180 (Press CTRL+C to quit)
INFO:     127.0.0.1:46918 - "GET / HTTP/1.1" 404 Not Found  **主要问题是api连接失败**
大模型回答：127.0.0.1:37376 - "GET / HTTP/1.1" 404 只说明你访问了错的地址/方法；服务本身已经成功启动了
新开一个终端，输入：
curl http://localhost:8180/v1/chat/completions \pletions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "/home/server/project/baiduERNIE-4.5-0.3B-Base-Paddle",
    "messages": [{"role":"user","content":"用三句话介绍复兴号"}],
    "max_tokens": 64
  }'
  就可以使用服务了




# ernie4.5-0.3B-部署教程-A100
