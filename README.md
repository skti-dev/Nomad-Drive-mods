# Mods do Nomad Drive

Mods BepInEx para o **Nomad Drive**, feitos para co-op e publicados no Nexus.

> O Nomad Drive é um jogo de terceiros. Estes mods são **não oficiais**, feitos por fã, sem ligação com os desenvolvedores do jogo.

| Mod | Versão | O que faz |
|---|---|---|
| [Cozinha Extra](mods/CozinhaExtra/LEIA-ME.txt) (*Extra Cooking*) | 1.5.0 | sopas e latas aquecidas na panela, pratos e canecas |
| [Sponge Wash](mods/SpongeWash/LEIA-ME.txt) | 1.2.0 | lavar a esponja com água |

Textos em português (Brasil) ou inglês, conforme o idioma do jogo. Tudo usa a tecla **K**, e o painel de ações do jogo mostra o que ela vai fazer.

## Cozinha Extra

Água e ingrediente (tomate, batata ou cogumelo) na panela, panela no fogão aceso e, em 60 segundos, sopa. Latas do jogo (sopa de tomate, feijão, atum) podem ser despejadas e aquecidas na panela. A comida pronta é servida em pratos ou canecas. Detalhes em [LEIA-ME.txt](mods/CozinhaExtra/LEIA-ME.txt).

| Cozinhando | Sopa pronta |
|---|---|
| ![Tomate cozinhando na panela](mods/CozinhaExtra/nexus/imagens/tomate-cozinhando.png) | ![Sopa de tomate pronta na panela](mods/CozinhaExtra/nexus/imagens/sopa-pronta.png) |
| **No prato** | **Na caneca** |
| ![Prato com sopa de tomate](mods/CozinhaExtra/nexus/imagens/prato-com-sopa.png) | ![Caneca com sopa](mods/CozinhaExtra/nexus/imagens/caneca-com-sopa.png) |

## Sponge Wash

Lava a esponja com água de uma garrafa, cantil ou balde (tecla K), e deixa a limpeza no balde com água 3x mais rápida, gastando metade da água. Detalhes em [LEIA-ME.txt](mods/SpongeWash/LEIA-ME.txt).

| Lavar esponja [K] | Esponja limpa |
|---|---|
| ![Ação "Lavar esponja" no painel do jogo](mods/SpongeWash/nexus/imagens/lavar-esponja.png) | ![Aviso de que a esponja já está limpa](mods/SpongeWash/nexus/imagens/esponja-limpa.png) |

## Instalação (jogador)

Em co-op, **todos os jogadores** precisam instalar, com a mesma versão do mod.

1. Instale o [BepInExPack_NomadDrive](https://www.nexusmods.com/nomaddrive/mods/7) (precisa de login no Nexus): extraia na pasta do jogo (Steam > botão direito em Nomad Drive > Gerenciar > Procurar arquivos locais), de modo que o `winhttp.dll` fique ao lado de `Nomad Drive.exe`.
2. Extraia o zip do mod (ex.: `mods/CozinhaExtra/nexus/CozinhaExtra-1.5.0.zip`, `mods/SpongeWash/nexus/SpongeWash-1.2.0.zip`) na mesma pasta. O resultado deve ser:
   - `BepInEx\plugins\CozinhaExtra\CozinhaExtra.dll`
   - `BepInEx\plugins\SpongeWash\SpongeWash.dll`
3. Abra o jogo pela Steam.

Configuração: depois de abrir o jogo uma vez, edite o `.cfg` do mod em `BepInEx\config\`. Para desinstalar, apague a pasta do mod em `BepInEx\plugins\`; os saves não são afetados.

## Requisitos (desenvolvimento)
- Nomad Drive (Steam) com o **BepInExPack_NomadDrive** instalado.
- .NET SDK 8 (compila `net472` contra as DLLs do jogo).
- Para pesquisa: `dotnet tool install -g ilspycmd`; Python 3 para `tools/unity-dump`.

## Desenvolvimento
```bash
dotnet build mods/CozinhaExtra -c Release   # compila e copia para BepInEx/plugins do jogo
bash tools/decompilar.sh                    # código do jogo em .game-sources/ (consulta)
```

Fluxo de trabalho e regras: [CLAUDE.md](CLAUDE.md) e [specs/](specs/README.md).

## Licença

O código dos mods deste repositório está sob a licença MIT (veja [LICENSE](LICENSE)).

O BepInEx (incluindo os `lib/BepInEx.dll` versionados aqui para compilar) e os demais arquivos de terceiros mantêm suas próprias licenças; o BepInEx é distribuído sob a LGPL-2.1. O jogo Nomad Drive e seus assets pertencem aos respectivos donos.
