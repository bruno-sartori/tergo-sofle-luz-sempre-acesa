# Tergo Sofle com a luz sempre acesa

Fork do [firmware oficial da Tergo](https://github.com/TergoTeclados/vial-qmk-firmware) (teclado com fio) com duas diferenças no código:

1. **A luz RGB não apaga mais após 90 segundos sem digitar.** É o `RGB_MATRIX_TIMEOUT` em `0`, em [`config.h`](../keyboards/tergo_sofle/keymaps/default/config.h).
2. **A luz acende sempre que um PC reconhece o teclado**, ao ligar o cabo ou ao trocar o KVM. É a função `notify_usb_device_state_change_user`, em [`keymap.c`](../keyboards/tergo_sofle/keymaps/default/keymap.c). Ela acende mesmo que a luz tenha sido apagada pela tecla ou por um programa.

O firmware apaga a luz quando a porta USB entra em suspensão. Se o PC suspende sem avisar o USB, ela continua acesa. As telas OLED continuam apagando após 60 segundos.

## Arquivos

| Arquivo | O que é |
|---|---|
| `tergo_sofle_v109_abnt2_LUZ_SEMPRE_ACESA_KVM.uf2` | v1.09 ABNT2 compilada deste código, com as duas diferenças. |
| `tergo_sofle_v109_abnt2_LUZ_SEMPRE_ACESA.uf2` | Só a primeira diferença: v1.09 ABNT2 oficial com só o tempo alterado direto no binário (4 bytes, no endereço `0x10007610`: de 90000 para `0xFFFFFFFF`). Não foi compilado a partir deste código. |
| `original_firmware_tergo_sofle_v109_abnt2.uf2` | v1.09 ABNT2 oficial, sem alteração, para voltar atrás. |

## Quando sair uma versão nova da Tergo

1. Traga as novidades: botão **Sync fork** no GitHub, ou:

   ```bash
   git fetch upstream
   git merge upstream/vial
   git push
   ```

2. Compile no GitHub: **Actions** > **Build Tergo Sofle Firmware** > **Run workflow** (em versão, ponha a da Tergo, ex.: `1.10`; ela aparece na tela OLED). Leva cerca de 1 minuto. Baixe o `.uf2` **abnt2** em **Artifacts**, na página da execução.
3. No Vial, salve o layout (`Ctrl+S`): um firmware recompilado volta as teclas para o padrão de fábrica.
4. Grave nas duas metades, seguindo o [guia da Tergo](https://tergoteclados.github.io/Tergo-Sofle-Documentation/docs/guias/especifico_versao_padrao/COMO_ATUALIZAR_FIRMWARE), e recarregue o layout no Vial.
