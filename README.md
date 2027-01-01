<img src="logo.svg" width="96" alt="Fluss Pro">

# Fluss Pro

Aplica curvas de aceleração direto nos keyframes do **Premiere Pro 25.6, 2026 e 2027**, sem copiar nem colar atributos. Gratuito.

É o [Fluss](https://github.com/FelyxArk/fluss) feito para as versões novas do Premiere. Para versões anteriores ao 25.6, continue usando o Fluss.

## O que ele faz

- **Aplicar direto:** desenhe a curva e clique em Aplicar. Os tempos e os valores dos keyframes continuam os mesmos, e um Ctrl+Z desfaz.
- **Só o selecionado:** a curva vai para os keyframes marcados no Effect Controls, em uma ou mais propriedades.
- **Suas curvas:** as curvas salvas ficam numa linha que rola para o lado. Ctrl + scroll muda o tamanho.
- **Atalhos:** na engrenagem ao lado do Aplicar, escolha uma tecla ou um botão lateral do mouse para abrir o Fluss Pro e outro para aplicar a curva do gráfico. Eles vêm desligados e só funcionam com o Premiere na frente.

## Instalar

Pelo [Frey Hub](https://github.com/FelyxArk/frey-hub/releases/latest) (0.1.38 ou mais novo para o 25.6 e o 2026), ou à mão:

1. Baixe o zip da [última versão](https://github.com/FelyxArk/fluss-pro/releases/latest) e extraia inteiro para uma pasta.
2. Feche o Premiere e abra `Instalar.cmd`.
3. Abra o Premiere: **Window > Extensions > Fluss Pro**.

Para remover, feche o Premiere e abra `Remover.cmd`.

## Bom saber

- Só Windows, por enquanto.
- Testado no Premiere 2026 e no 2027. No 25.6 ainda não: se algo falhar, conte para a gente.
- O Fluss Pro entra no lugar do Fluss, e as suas curvas salvas continuam. Dá para voltar ao Fluss instalando-o de novo.
- Áudio, keyframes Hold e Position com caminho desenhado à mão ainda usam o jeito do Fluss, com cópia e colagem.
- O motor é instalado pelo Creative Cloud. Se ele faltar ou falhar, o instalador copia o motor direto para os plug-ins do Premiere.
- A extensão não tem assinatura da Adobe. O instalador liga a opção do Premiere que aceita extensões assim (`PlayerDebugMode`, CSXS.11 a CSXS.14), que vale para todas as extensões CEP do seu usuário do Windows.

## English

Fluss Pro applies easing curves straight to the selected keyframes in **Premiere Pro 25.6, 2026 and 2027** (Windows; not tested in 25.6 yet), with no copying or pasting of attributes. It is free and takes the place of [Fluss](https://github.com/FelyxArk/fluss); your saved curves stay. The gear next to Apply sets a key or side mouse button to open it and another to apply the curve. Install it with [Frey Hub](https://github.com/FelyxArk/frey-hub/releases/latest), or download the zip, extract it, close Premiere and run `Instalar.cmd`. For versions before 25.6, keep using Fluss.

---

Apache 2.0, de Felix ([FelyxArk](https://github.com/FelyxArk)). Projeto independente, sem vínculo com a Adobe.
