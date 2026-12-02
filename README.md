<p align="center"><img src="https://raw.githubusercontent.com/mymagichome/mmh-core-dist/main/logo.png" alt="My Magic Home" width="120"></p>

# MMH Core

Integração da **My Magic Home** para Home Assistant: o que é igual em todas as casas
(salvar cena, nomes dos aparelhos, estrutura da casa, ícones das abas, áreas).

Instalação: HACS → Integrações → ⋮ → Repositórios personalizados →
`https://github.com/mymagichome/mmh-core-dist` (categoria **Integração**) → instalar
**MMH Core** → reiniciar → Configurações → Dispositivos e serviços → Adicionar → **MMH Core**.

Serviços: `mmh_core.salvar_cena`, `mmh_core.renomear`, `mmh_core.estrutura`,
`mmh_core.sincronizar_icones`, `mmh_core.organizar_areas`, `mmh_core.limpar_areas`,
`mmh_core.tomada_timer`, `mmh_core.tomada_agenda` e `mmh_core.tomada_aparelho`.

## Tomadas

- **Aparelho da tomada:** etiqueta do HA com o prefixo `mmh_ap_` (ex.: `mmh_ap_umidificador`). O
  nome e o ícone da etiqueta aparecem no card. As padrão (Carregador, Umidificador, TV, Abajur,
  Cafeteira, Ventilador, Ferro de passar, Secador, Aquecedor, Roteador) são criadas uma vez; o
  cliente cria as dele pelo card ("Difusor de óleo"). `mmh_core.tomada_aparelho` escolhe, cria ou
  tira o aparelho da tomada (funciona para usuário que não é administrador).
- **Timer:** `mmh_core.tomada_timer` com `entity_id` e `minutos` (ou `cancelar: true`). Desligada,
  liga agora; desligada por outro caminho, o timer é cancelado; sobrevive a reinício.
- **Agenda:** `mmh_core.tomada_agenda` com `liga`, `desliga` (HH:MM) e `dias` (0 = segunda …
  6 = domingo). Desliga antes do liga = desliga no dia seguinte.
- **`sensor.mmh_tomadas_programacao`:** atributos `tomadas` (timer, agenda e próximo evento de
  cada tomada) e `aparelhos` (catálogo com nome e ícone).

O pacote da integração vem no `mmh_core.zip` de cada versão (Releases). A pasta
`custom_components/mmh_core` deste repositório tem só o `manifest.json`, que o HACS
usa para reconhecer a integração.
