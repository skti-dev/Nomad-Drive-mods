# Mods do Nomad Drive

Mods BepInEx para o jogo **Nomad Drive**, feitos para co-op: cozinhar sopas na panela e lavar a esponja.

![BepInEx](https://img.shields.io/badge/BepInEx-mod-f2a900)
![C# .NET Framework 4.7.2](https://img.shields.io/badge/C%23-.NET%204.7.2-512bd4?logo=dotnet)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

![Sopa de tomate pronta na panela, com o aviso de porções embaixo da mira](mods/CozinhaExtra/nexus/imagens/sopa-pronta.png)

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

> O Nomad Drive é um jogo de terceiros. Estes mods são **não oficiais**, feitos por fã, sem ligação com os desenvolvedores do jogo.

## Sobre

Dois mods para quem joga Nomad Drive, publicados no Nexus. Precisam do jogo (Steam) e do [BepInExPack_NomadDrive](https://www.nexusmods.com/nomaddrive/mods/7); os textos saem em português (Brasil) ou inglês, conforme o idioma do jogo.

| Facilidade de uso | Status |
|---|---|
| Baixa e instala | Funcional |

| Mod | Versão | O que faz |
|---|---|---|
| [Cozinha Extra](mods/CozinhaExtra/LEIA-ME.txt) (*Extra Cooking*) | 1.5.0 | sopas e latas aquecidas na panela, pratos e canecas |
| [Sponge Wash](mods/SpongeWash/LEIA-ME.txt) | 1.2.0 | lavar a esponja com água |

## Funcionalidades

Tudo usa a tecla **K**, e o painel de ações do jogo mostra o que ela vai fazer.

### Cozinha Extra

- Sopa de tomate, batata ou cogumelo: água e ingrediente na panela, no fogão aceso, por 60 segundos.
- Latas do jogo (sopa de tomate, feijão, atum) despejadas e aquecidas na panela.
- Comida servida em pratos ou canecas (atum quente só no prato).
- Sopa pronta que fica no fogo evapora.
- Conteúdo das panelas, pratos e canecas são salvos com o mundo.

Detalhes em [LEIA-ME.txt](mods/CozinhaExtra/LEIA-ME.txt).

### Sponge Wash

- Lava a esponja com água de uma garrafa, cantil ou balde.
- A limpeza no balde com água fica 3x mais rápida e gasta metade da água.

Detalhes em [LEIA-ME.txt](mods/SpongeWash/LEIA-ME.txt).

## Imagens

### Cozinha Extra

| Cozinhando | No prato |
|---|---|
| ![Tomate cozinhando na panela, com água e progresso embaixo da mira](mods/CozinhaExtra/nexus/imagens/tomate-cozinhando.png) | ![Prato com sopa de tomate](mods/CozinhaExtra/nexus/imagens/prato-com-sopa.png) |
| **Na caneca** | **Falta água** |
| ![Caneca com sopa de tomate](mods/CozinhaExtra/nexus/imagens/caneca-com-sopa.png) | ![Aviso de que o tomate precisa de mais água e ação de pôr água no painel](mods/CozinhaExtra/nexus/imagens/falta-agua-na-panela.png) |

### Sponge Wash

| Lavar esponja [K] | Esponja limpa |
|---|---|
| ![Ação "Lavar esponja" no painel do jogo](mods/SpongeWash/nexus/imagens/lavar-esponja.png) | ![Aviso de que a esponja já está limpa](mods/SpongeWash/nexus/imagens/esponja-limpa.png) |

## Como usar

### Instalar (jogador)

Em co-op, **todos os jogadores** precisam instalar, com a mesma versão do mod.

1. Instale o [BepInExPack_NomadDrive](https://www.nexusmods.com/nomaddrive/mods/7) (precisa de login no Nexus): extraia na pasta do jogo (Steam > botão direito em Nomad Drive > Gerenciar > Procurar arquivos locais), de modo que o `winhttp.dll` fique ao lado de `Nomad Drive.exe`.
2. Extraia o zip do mod na mesma pasta: [CozinhaExtra-1.5.0.zip](mods/CozinhaExtra/nexus/CozinhaExtra-1.5.0.zip) e/ou [SpongeWash-1.2.0.zip](mods/SpongeWash/nexus/SpongeWash-1.2.0.zip). O resultado deve ser:
   - `BepInEx\plugins\CozinhaExtra\CozinhaExtra.dll`
   - `BepInEx\plugins\SpongeWash\SpongeWash.dll`
3. Abra o jogo pela Steam.

Para desinstalar, apague a pasta do mod em `BepInEx\plugins\`; os saves continuam abrindo.

### Rodar localmente

Requisitos (para compilar): Nomad Drive instalado pela Steam com o BepInExPack_NomadDrive e [.NET SDK](https://dotnet.microsoft.com/) 8.

```bash
git clone https://github.com/skti-dev/Nomad-Drive-mods.git
cd Nomad-Drive-mods
dotnet build mods/CozinhaExtra -c Release
dotnet build mods/SpongeWash -c Release
```

O build compila contra as DLLs do jogo e copia o mod para `BepInEx\plugins`.

| Comando | O que faz |
|---|---|
| `dotnet build mods/<Mod> -c Release` | Compila e copia o mod para a pasta do jogo |
| `dotnet build mods/<Mod> -c Release -p:CopyToGame=false` | Só compila |
| `dotnet run --project tools/RefCheck -- "<jogo>/Nomad Drive_Data/Managed" <dll>` | Confere se a DLL só usa o que existe no jogo |
| `bash tools/decompilar.sh` | Gera o código do jogo em `.game-sources/` para consulta (requer `ilspycmd`) |

Fluxo de trabalho e regras: [CLAUDE.md](CLAUDE.md) e [specs/](specs/README.md).

## Configuração

Não há variáveis de ambiente. Depois de abrir o jogo uma vez, ajuste tecla e valores no `.cfg` do mod em `BepInEx\config\`:

| Mod | Arquivo |
|---|---|
| Cozinha Extra | `seabra.nomaddrive.cozinhaextra.cfg` |
| Sponge Wash | `SpongeWash.cfg` |

Se o jogo estiver em outra biblioteca Steam, ajuste `GameDir` no `.csproj` antes de compilar.

## Stack

- C# (`net472`), compilado com .NET SDK 8
- [BepInEx](https://github.com/BepInEx/BepInEx) e Harmony
- Unity e Mirror (bibliotecas do jogo)
- Python para as ferramentas de pesquisa em `tools/unity-dump`

## Estrutura

```
mods/
├── CozinhaExtra/    # código, LEIA-ME, CHANGELOG e nexus/ (zips e imagens)
└── SpongeWash/      # idem
specs/               # especificações do sistema e das features
tools/
├── RefCheck/        # confere referências da DLL contra o jogo
└── unity-dump/      # lê os bundles do jogo
```

## Créditos e avisos

- Nomad Drive © Indie Devil. O jogo e seus assets (inclusive o que aparece nas imagens) pertencem aos respectivos donos.
- Mods não oficiais, feitos por fã.
- [BepInEx](https://github.com/BepInEx/BepInEx) é distribuído sob a LGPL-2.1; o BepInExPack_NomadDrive é de papiophidian.

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE).

Os arquivos de terceiros mantêm suas próprias licenças, incluindo os `lib/BepInEx.dll` versionados aqui para compilar (LGPL-2.1).

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
