<p align="center"><img src="https://raw.githubusercontent.com/mymagichome/mmh-core-dist/main/logo.png" alt="My Magic Home" width="120"></p>

# MMH Core

Integração da **My Magic Home** para Home Assistant: o que é igual em todas as casas
(salvar cena, nomes dos aparelhos, estrutura da casa, ícones das abas, áreas).

Instalação: HACS → Integrações → ⋮ → Repositórios personalizados →
`https://github.com/mymagichome/mmh-core-dist` (categoria **Integração**) → instalar
**MMH Core** → reiniciar → Configurações → Dispositivos e serviços → Adicionar → **MMH Core**.

Serviços: `mmh_core.salvar_cena`, `mmh_core.renomear`, `mmh_core.estrutura`,
`mmh_core.sincronizar_icones`, `mmh_core.organizar_areas`, `mmh_core.limpar_areas`.

O pacote da integração vem no `mmh_core.zip` de cada versão (Releases). A pasta
`custom_components/mmh_core` deste repositório tem só o `manifest.json`, que o HACS
usa para reconhecer a integração.
