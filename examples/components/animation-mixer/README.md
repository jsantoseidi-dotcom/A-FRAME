# animation-mixer

Demonstração do componente do A-Frame Extras que controla clips de animação incluídos em modelos glTF/GLB.

- Coleção: `aframe-extras`
- Versão fixada: `7.7.0`
- Licença do projeto: MIT
- A-Frame fixado: `1.7.1`
- Modelo: RobotExpressive.glb, exemplo do projeto three.js
- [Abrir a demonstração](./index.html)

## API usada

O exemplo carrega o modelo com o componente nativo `gltf-model` e acrescenta:

```html
animation-mixer="clip: Idle; loop: repeat"
```

A documentação do loader descreve `clip` como nome ou padrão dos clips, e `loop` com os modos `once`, `repeat` e `pingpong`. O exemplo pede o clip `Idle`; a presença desse nome tem de ser confirmada no próprio asset durante o teste no browser.

## Dependências

```html
<script src="https://aframe.io/releases/1.7.1/aframe.min.js"></script>
<script src="https://cdn.jsdelivr.net/gh/c-frame/aframe-extras@7.7.0/dist/aframe-extras.min.js"></script>
```

A versão 7.7.0 do A-Frame Extras declara compatibilidade com A-Frame 1.7.x. O diretório comunitário regista animation-mixer como mantido e confirmado com A-Frame 1.8.0; para esta página foi escolhida a combinação conservadora explicitamente coberta pelo README do pacote (A-Frame 1.7.1 + Extras 7.7.0).

## Execução

Abre a página no GitHub Pages ou serve o repositório por HTTP. É necessária ligação à Internet para obter A-Frame, A-Frame Extras e o modelo GLB. Não há etapa de build.

## Validação

**Implementado; validação manual pendente.** Não foi executado num browser nesta revisão. Confirmar o carregamento do modelo, a existência do clip `Idle`, a reprodução contínua e a ausência de erros na consola. Não interpretar a criação do HTML nem a documentação como teste funcional.

## Fontes primárias

- [A-Frame Extras — repositório e matriz de compatibilidade](https://github.com/c-frame/aframe-extras)
- [A-Frame Extras — documentação dos loaders e animation-mixer](https://github.com/c-frame/aframe-extras/blob/master/src/loaders/README.md)
- [three.js — RobotExpressive.glb e exemplo](https://github.com/mrdoob/three.js/tree/dev/examples/models/gltf/RobotExpressive)
- [Diretório comunitário A-Frame](https://github.com/c-frame/aframewiki/blob/gh-pages/en/pages/component-directory.md)
