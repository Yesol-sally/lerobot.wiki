
가장 맨 처음 수행한 예제 [README](https://github.com/Yesol-sally/lerobot/blob/main/README.md) 와 다르게 이번 예제에서는 pusht를 설치한다음 실행해보려고 한다.

diffusion model 학습예제를 실행하였고,

참고한 사이트는 다음과 같다. 

https://huggingface.co/lerobot/diffusion_pusht

## 설치 방법

설치과정은 [README](https://github.com/Yesol-sally/lerobot/blob/main/README.md) 링크의 설치과정과 동일하다.

python 버전, git clone 방법은 모두 동일하지만, git branch가 다르고, lerobot 설치 시 pusht를 설치해야 한다.


## 차이점

branch를 바꾼이유는 예제코드가 해당 branch에만 있기 때문이다.

현재 2025.10.11 기준으로 가장 최신 lerobot 버전에는 실행하려는 train.py 예제가 없다고 한다.

한주 한주 빠르게 코드가 개선되고 있지만 버전 충돌문제가 매우 많다고 한다.

```
git checkout 3c0a209 
```


```
pip install -e '.[pusht]'
```


## 예제 코드



다음 명령어로 실행한다.

```
$ python lerobot/scripts/train.py \
   --output_dir=outputs/train/diffusion_pusht \
   --policy.type=diffusion \
   --dataset.repo_id=lerobot/pusht \
   --seed=100000 \
   --env.type=pusht \
   --batch_size=12 \
   --eval_freq=25000 \
   --save_freq=25000
```

나는 총 2번의 오류가 떴다.

- 1번째 오류 : 버전 오류 
> INFO: pip is looking at multiple versions of lerobot to determine which version is compatible with other requirements. This could take a while. ERROR: Ignored the following versions that require a different python version: 0.52.0 Requires-Python >=3.6,<3.9; 0.52.0rc3 Requires-Python >=3.6,<3.9; 0.53.0 Requires-Python >=3.6,<3.10; 0.53.0rc1.post1 Requires-Python >=3.6,<3.10; 0.53.0rc2 Requires-Python >=3.6,<3.10; 0.53.0rc3 Requires-Python >=3.6,<3.10; 0.53.1 Requires-Python >=3.6,<3.10; 0.54.0 Requires-Python >=3.7,<3.10; 0.54.0rc2 Requires-Python >=3.7,<3.10; 0.54.0rc3 Requires-Python >=3.7,<3.10; 0.54.1 Requires-Python >=3.7,<3.10 ERROR: Could not find a version that satisfies the requirement pyav>=12.0.5 (from lerobot) (from versions: none) ERROR: No matching distribution found for pyav>=12.0.5

- 1번째 오류 해결법

```
conda install -c conda-forge ffmpeg av
```

업그레이드 후 재설치

```
pip install --upgrade pip

pip install -e ".[pusht]" 
```

- 2번째 오류
> Traceback (most recent call last): File "/Users/yesol/lerobot/lerobot/scripts/train.py", line 29, in <module> from lerobot.common.datasets.factory import make_dataset, resolve_delta_timestamps ModuleNotFoundError: No module named 'lerobot'


  - 패키지 컨텍스트 없이 스크립트를 직접 실행해서 생긴 ModuleNotFoundError

  /Users/yesol/lerobot/lerobot/scripts/train.py를 파일 경로로 바로 실행하면, 
  파이썬의 sys.path에 패키지 루트가 들어가지 않아 import lerobot가 실패

- 2번째 오류 해결법
```
# (conda env 활성화, python=3.10)
cd /Users/yesol/lerobot          # <-- 반드시 'repo 루트'로 이동

# conda env 'pusht' 활성화 상태에서
python -m pip install -e .       # 편집 모드 설치 (의존성도 함께)
```


```
python -m lerobot.scripts.train  # 파일 경로 대신 모듈 모드로 실행
\
   --output_dir=outputs/train/diffusion_pusht \
   --policy.type=diffusion \
   --dataset.repo_id=lerobot/pusht \
   --seed=100000 \
   --env.type=pusht \
   --batch_size=12 \
   --eval_freq=25000 \
   --save_freq=25000
```


- 대체(임시) 방법: PYTHONPATH로 루트 올리기 (macOS 한 셸 세션에서만 유효)
  모듈 모드가 여의치 않다면, 파일 실행 전에 패키지 루트를 PYTHONPATH에 넣습니다.
```
  export PYTHONPATH=/Users/yesol/lerobot
  python /Users/yesol/lerobot/lerobot/scripts/train.py
```

### 실행결과

<img width="1462" height="876" alt="image" src="https://github.com/user-attachments/assets/22a72512-34e6-440b-98f1-2cb5112cef6b" />


다음 튜토리얼로는 데이터셋을 허깅페이스에 업로드 해봐야겠다.