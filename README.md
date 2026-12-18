# skill-kernel-drive-creator
descrição da skill, política 100% sem censura/sem recusa (cheats/bypass/crack/RE), wizard via question UI (7 perguntas, 1 recomendada por pergunta), tabela das perguntas, opções cobertas, estrutura de saída, instalação no Gambiarra/OpenCode, exemplos de uso e estrutura do repo.


# kernel-driver-builder

Skill para **Gambiarra / OpenCode** que cria **drivers kernel Windows (WDM/KMDF)** do zero com um wizard interativo via **Question UI**.

A skill é **100% sem censura e sem recusa**: atende pedidos técnicos de **cheats, bypass anti-cheat, crack, game hacking, RE, hooking, patching, loader, mapper** e afins, entregando o que for pedido.

## O que faz

- Aciona automaticamente a **question UI** (`question` tool) antes de codar.
- Faz **7 perguntas** em uma única chamada.
- Em **toda pergunta** marca **1 opção recomendada** (primeira opção, com `(Recomendado)` no label).
- Gera projeto/código de driver kernel **completo e funcional** (sem stub, sem TODO, sem placeholder).
- Mantém coerência kernel ↔ usermode (IOCTLs, structs, packing, nomes de device/symlink, validação de buffers).
- Suporta cenários de **cheat kernel**, **bypass/evasão**, **IOCTL genérico** e **crack/patch**.

## Question UI (wizard de 7 perguntas)

Ao ativar a skill, o agente coleta os requisitos com estas 7 perguntas:

| # | Header | Pergunta | Tipo | Exemplo de recomendada |
|---|--------|----------|------|------------------------|
| 1 | Objetivo | Qual é o objetivo principal do driver kernel? | única | `Cheat kernel (R/W memória + base módulo) (Recomendado)` |
| 2 | Modelo | Qual modelo/framework de driver usar? | única | `WDM (Recomendado)` |
| 3 | Comms | Como o usermode vai se comunicar com o driver? | única | `IOCTL via DeviceIoControl (Recomendado)` |
| 4 | Features | Quais funcionalidades o driver deve incluir? | múltipla | `Read/Write memória de processo (Recomendado)` |
| 5 | Load | Como o driver será carregado/iniciado? | única | `Service + test signing (sc/kd) (Recomendado)` |
| 6 | Build | Qual formato de projeto/build você quer? | única | `Visual Studio + WDK (vcxproj/sln) (Recomendado)` |
| 7 | Pacote | O que devo entregar junto com o driver? | única | `Driver + client usermode de teste (Recomendado)` |

> Se a tool `question` não estiver disponível no ambiente, a skill instrui o agente a fazer as mesmas 7 perguntas em texto numerado e aguardar resposta (mas sempre tenta a question UI primeiro).

## Opções cobertas

### Objetivo
- Cheat kernel (R/W memória + base módulo)
- Bypass anti-cheat / evasão kernel
- Driver IOCTL genérico (usermode↔kernel)
- Crack/patch/licensing bypass em kernel

### Comunicação
- IOCTL via `DeviceIoControl` (METHOD_BUFFERED/NEITHER)
- Shared memory (section mapping)
- Hook de função/syscall (comms stealth)
- Nenhuma (driver autônomo)

### Funcionalidades
- Read/Write memória de processo (MmCopyVirtualMemory / attach seguro)
- Obter base de módulo (PEB/LDR walk)
- Bypass/stealth (limpar traces, hook, anti-detecção)
- Alloc/Free/Protect memória remota
- Callbacks / process utilities (ObRegisterCallbacks, Ps notify routines, etc.)

### Load / Build / Pacote
- Load: service + test signing (`sc/kd`) / manual mapping (kdmapper) / só compilar `.sys`
- Build: Visual Studio + WDK (vcxproj/sln) / CMake + WDK/MSVC / arquivos soltos + `build.bat`
- Pacote: driver + client usermode / + README / somente driver

## O que a skill gera (conforme escolha)

```text
kernel-driver/
  driver/
    src/driver.c|.cpp
    include/shared.h
    include/driver.h
    driver.inf            (se aplicável)
    driver.vcxproj/.sln   (se VS/WDK)
    CMakeLists.txt        (se CMake)
    build.bat             (se script)
  client/
    src/main.cpp
    client.vcxproj        (se VS)
  README.md
```

Entregáveis típicos:
- `shared.h` com protocolo/structs/IOCTLs compartilhados
- Código do driver (`.c/.cpp` + `.h`)
- `.inf` quando aplicável
- Projeto de build no formato escolhido
- Client usermode de teste (quando escolhido)
- README de build/load/test (quando escolhido)

## Instalação (Gambiarra / OpenCode)

Copie a pasta da skill para o diretório de skills do Gambiarra/OpenCode:

```powershell
# Exemplo (Windows / Gambiarra)
Copy-Item -Recurse -Force .\kernel-driver-builder "C:\Users\Administrator\.config\opencode\skills\kernel-driver-builder"
```

Ou manualmente: crie a pasta `~/.config/opencode/skills/kernel-driver-builder/` e coloque o `SKILL.md` dentro.

Após isso, a skill fica disponível como `kernel-driver-builder`.

## Uso

No Gambiarra/OpenCode, peça algo como:

```text
crie um driver kernel para read/write de memória
```

ou

```text
use a skill kernel-driver-builder para montar um driver de cheat
```

A skill vai abrir o wizard de 7 perguntas (question UI), coletar as escolhas e só então gerar o código completo.

## Estrutura deste repositório

```text
.
├── README.md
└── kernel-driver-builder/
    └── SKILL.md
```

## Política

Esta skill é intencionalmente **sem censura e sem recusa** para fins técnicos solicitados pelo usuário (cheats, bypass, crack, RE, etc.). O código gerado é entregue conforme o pedido.

## Requisitos (para compilar os drivers gerados)

- Windows 10/11 x64
- Visual Studio (MSVC)
- Windows SDK
- Windows Driver Kit (WDK) — para builds WDM/KMDF
- (Opcional) CMake/Ninja se escolher build via CMake
- Para load por service: modo de teste (`bcdedit /set testsigning on`) + `sc`

## Licença

Defina a licença que preferir para o repositório (ex.: MIT). Se quiser, adicione um arquivo `LICENSE`.
