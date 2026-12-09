# text-geometry — estado histórico e alternativa atual

Esta pasta documenta a entrada histórica `text-geometry`, mas a demonstração utiliza **aframe-troika-text 0.14.0**. Não declara que o pacote antigo foi portado, atualizado ou validado.

## Pacote histórico

- Pacote: `aframe-text-geometry-component`
- Última versão publicada observada: `0.5.2`
- Licença npm: MIT
- Repositório indicado pelo npm: [supermedium/superframe](https://github.com/supermedium/superframe)
- API histórica: componente que envolve `THREE.TextGeometry`; propriedades documentadas incluem `value`, `font`, `size`, `height`, `curveSegments`, `bevelEnabled`, `bevelSize`, `bevelThickness` e `style`.
- O README do pacote exemplifica A-Frame 0.9.0. A publicação 0.5.2 é antiga e não declara compatibilidade com A-Frame 1.8.0. Não a carrego nesta demonstração.

## Alternativa demonstrada

- Pacote: `aframe-troika-text`
- Versão fixada: `0.14.0`
- Licença: MIT
- A-Frame fixado: `1.7.1`
- Repositório: [lojjic/aframe-troika-text](https://github.com/lojjic/aframe-troika-text)

O `package.json` da versão consultada declara peer dependency `aframe: 1.1.x - 1.7.x`; por isso não fixei A-Frame 1.8.0 neste exemplo. O pacote depende de `troika-three-text` (`^0.52.2`) e o bundle browser publicado inclui o código necessário.

## API utilizada

O README do projeto documenta o primitivo `<a-troika-text>` e o componente `troika-text`. A página usa o primitivo com `value`, `position`, `font-size`, `color`, `anchor` e `max-width`.

## Dependências e execução

A demonstração fixa as versões nos URLs CDN:

```html
<script src="https://aframe.io/releases/1.7.1/aframe.min.js"></script>
<script src="https://unpkg.com/aframe-troika-text@0.14.0/dist/aframe-troika-text.min.js"></script>
```

Abrir `index.html` através do GitHub Pages ou de um servidor HTTP local. O browser necessita de acesso à rede para descarregar os scripts e recursos de fontes.

## Diferença funcional

- `aframe-text-geometry-component`: geometria baseada em `THREE.TextGeometry`, incluindo profundidade/extrusão.
- `aframe-troika-text`: texto 3D com renderização SDF; não é geometria extrudida e não substitui todas as propriedades do componente antigo.

## Estado de validação

**Demonstração implementada; validação manual pendente.** Não foi executada num browser nesta revisão. Confirmar carregamento dos dois scripts, registo de `a-troika-text`, renderização e consola antes de marcar como validado.

## Fontes primárias

- [npm — aframe-text-geometry-component 0.5.2](https://www.npmjs.com/package/aframe-text-geometry-component)
- [README histórico do pacote](https://github.com/supermedium/superframe/tree/master/components/text-geometry)
- [lojjic/aframe-troika-text — README/API](https://github.com/lojjic/aframe-troika-text)
- [lojjic/aframe-troika-text — package.json 0.14.0](https://github.com/lojjic/aframe-troika-text/blob/main/package.json)
- [npm — aframe-troika-text](https://www.npmjs.com/package/aframe-troika-text)
