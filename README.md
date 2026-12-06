# termux-llvm

O LLVM do Termux (aarch64) compilado no GitHub Actions a partir de uma branch do [`termux-packages`](https://github.com/termux/termux-packages), do mesmo jeito que o CI do próprio Termux faz, para usar uma versão que ainda não chegou ao repositório do Termux.

Criado em 2026-11-29 porque o Termux ainda está no LLVM 21.1.8, e o LLVM 22.1.8 (o mesmo do Fedora) está na branch `llvm-22` do PR [termux/termux-packages#29045](https://github.com/termux/termux-packages/pull/29045), aberto desde março.

## Compilar

```sh
gh workflow run build.yml -R JoaoRoch4/termux-llvm               # libllvm da branch llvm-22, aarch64
gh workflow run build.yml -R JoaoRoch4/termux-llvm -f ref=<branch ou commit> -f packages="libllvm"
# LLVM 23.1.7, o mesmo do rawhide (2026-12-05): a branch llvm-23 (3 commits: os bumps do 22 e o do 23, na 23.1.3) com a versão trocada
gh workflow run build.yml -R JoaoRoch4/termux-llvm -f ref=llvm-23 -f commits=3 \
  -f version=23.1.7 -f sha256=dad1251bcc0b96000c6dc68097b571b7de9794cb77c30c0adbd35d297de6923c
```

`version` e `sha256` trocam a versão das receitas do `libllvm` e do `flang` depois dos commits, para compilar uma versão menor mais nova que a da branch (os patches dela valem dentro da mesma versão maior). O SHA-256 é o do `llvm-project-<versão>.src.tar.xz` da release do LLVM (`gh api repos/llvm/llvm-project/releases/tags/llvmorg-<versão> --jq '.assets[] | select(.name | endswith(".src.tar.xz")) | .digest'`).

O workflow parte da `master` atual do `termux-packages` e reaplica por cima os últimos commits da branch do PR (`commits`, 2 por padrão: o bump do `libllvm` e o do `flang`): uma branch antiga compila contra um NDK que a imagem Docker de agora não tem mais (a `llvm-22` pedia o `android-ndk-r29` e falhou assim na primeira execução, 2026-11-29).

O `libllvm` gera todos os subpacotes: `clang` (com o `clang-format`, o `clang-tidy` e o `clangd`), `lld`, `llvm`, `llvm-tools`, `libcompiler-rt`, `lldb`, `mlir`, `libpolly`. No CI do Termux, o LLVM com o `flang` levou 4 h 50 num runner de 4 vCPUs; o limite de um job é 6 h. O repositório é público para os minutos serem gratuitos e o runner ter 4 vCPUs.

O resultado é o artifact `llvm-<arch>-<run>`, com os `.deb` e o `SHA256SUMS` (fica 30 dias).

### Os runtimes no LLVM 23

No LLVM 23, o `openmp` só existe como runtime, e a receita da `llvm-23` compila o `compiler-rt` e o `openmp` assim. Eles viram projetos CMake externos, que usam o sistema do host (Linux) se ninguém disser outro. O compiler-rt então gerava as builtins sem o sufixo `-android`, e todo link do configure dos runtimes falhava (a execução 47543486015: `Could NOT find Threads`). Só o sistema não basta: sem o `CMAKE_SYSTEM_PROCESSOR`, o CMake escolhe o ABI `armeabi` e o `-march=armv5te`, que o clang recusa (a execução 47561264106); o patch passa o processador como o `termux_step_configure_cmake` passa. Com ele o LLVM 23.1.7 compilou: a execução 47572426402 (2026-12-06, 2 h 30 de build), com a `clang_rt.builtins-aarch64-android.a`. O `patches/libllvm-runtimes-android.patch`, aplicado só a uma receita com runtimes, passa a eles o sistema Android, como o Termux configura os próprios projetos CMake. Ele também copia a `libunwind.a` do NDK para a pasta de recursos do clang do build, onde os runtimes linkam. Se o build falhar, o passo "The runtimes' configure logs" mostra essa pasta e os testes do configure que falharam.

## Usar no celular

Os pacotes **não são instalados**: trocar o `libllvm` do sistema quebraria o Mesa, o Rust e as ferramentas do Qt do Termux, ligados ao `libLLVM.so.21`. O `extract.sh` os desempacota numa pasta própria, ao lado:

```sh
gh run download <run> -R JoaoRoch4/termux-llvm -D ~/llvm-debs
./extract.sh ~/llvm-debs/llvm-aarch64-<run>      # no Termux, cria ~/llvm-22
source ~/llvm-22/env.sh                          # o clang 22 e as ferramentas primeiro no PATH
```

O `extract.sh` troca o RUNPATH dos binários para a `lib/` da pasta (antes da `$PREFIX/lib`, onde `libLLVM.so` é a do Termux), então eles rodam também sem o `env.sh`: é assim que o NDK do celular os usa (`~/android-sdk/termux-patch-ndk.sh`, que desde 2026-11-29 põe o clang, o lld e o llvm-ar do `~/llvm-22` no lugar dos do NDK r30).

Quando o Termux publicar a versão, basta um `pkg upgrade` e apagar a pasta.
