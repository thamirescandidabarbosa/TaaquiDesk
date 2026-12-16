# TaaquiDesk

Software de acesso remoto de código aberto, desenvolvido para o atendimento de suporte da Taaqui.

O TaaquiDesk é baseado no [RustDesk](https://github.com/rustdesk/rustdesk) e é distribuído sob a licença **GNU AGPL v3**. Este repositório contém o código-fonte completo, incluindo as nossas alterações.

## Download

Os instaladores para Windows ficam na página de [Releases](https://github.com/thamirescandidabarbosa/TaaquiDesk/releases/tag/nightly). Baixe o arquivo `taaquidesk-*-x86_64.exe`.

Enquanto o instalador não tiver assinatura digital reconhecida, o Windows pode mostrar um aviso de segurança na primeira execução. Baixe sempre deste repositório.

## O que mudamos em relação ao RustDesk

- Nome, ícones e identidade visual do TaaquiDesk
- Servidor de conexão e chave pública próprios, já configurados no aplicativo
- Nomes dos arquivos de instalação

## Compilação

O aplicativo é compilado automaticamente pelo GitHub Actions a partir deste repositório (workflow `Flutter Nightly Build`).

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org)

- Committers e reviewers: [thamirescandidabarbosa](https://github.com/thamirescandidabarbosa)
- Approvers: [thamirescandidabarbosa](https://github.com/thamirescandidabarbosa)

Privacy policy: This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

## Licença e créditos

- Licença: [GNU AGPL v3](LICENCE)
- Baseado no RustDesk, Copyright © Purslane Tech Pte. Ltd. Os avisos de copyright e de licença originais foram mantidos.
- O RustDesk é um projeto independente e **não** endossa nem apoia o TaaquiDesk.
