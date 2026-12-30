# aabb-collider

Componente de colisão por caixas alinhadas aos eixos (AABB) para entidades A-Frame.

- Pacote: `aframe-aabb-collider-component`
- Versão fixada: `3.2.2`
- Licença indicada na distribuição npm/CDN: MIT
- A-Frame usado: `1.8.0`
- Origem: [supermedium/superframe — componente aabb-collider](https://github.com/supermedium/superframe/tree/master/components/aabb-collider)
- Demonstração: [abrir index.html](./index.html)

## API usada

A demonstração utiliza as propriedades documentadas:

- `objects`: seletor CSS das entidades contra as quais testar interseções.
- `debug`: desenha auxiliares de visualização das caixas.
- `interval`: intervalo, em milissegundos, entre verificações.

Eventos observados no elemento que contém o componente:

- `hitstart`: começa uma interseção.
- `hitend`: termina uma interseção.

A documentação também lista `collideNonVisible`, `enabled`, `hitclosest` e `hitclosestclear`. Não são necessários nesta demonstração. Objetos-alvo em movimento devem ser marcados com o atributo `data-aabb-collider-dynamic`; o alvo deste exemplo é estático.

## Dependências e compatibilidade

Versões fixadas por CDN:

```html
<script src="https://aframe.io/releases/1.8.0/aframe.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/aframe-aabb-collider-component@3.2.2/dist/aframe-aabb-collider-component.min.js"></script>
```

O pacote `3.2.2` está listado na distribuição jsDelivr com licença MIT. O Component Directory comunitário classifica `aabb-collider` como mantido e indica confirmação com A-Frame 1.8.0. Esta indicação é uma referência comunitária, não um teste realizado neste repositório.

## Como executar

1. Abrir a página publicada ou servir a pasta por HTTP/HTTPS local.
2. Aguardar o carregamento da cena.
3. Observar a caixa azul a atravessar o alvo rosa.
4. Confirmar que o texto muda no início e no fim da interseção.

## Estado de validação

**Implementado; validação manual pendente.** A versão, a licença, a API e a compatibilidade declarada pelo diretório comunitário foram verificadas documentalmente. Não foi executado browser nesta revisão; CDN, consola e eventos reais ainda precisam de ser testados.

## Fontes

- [Repositório Superframe](https://github.com/supermedium/superframe)
- [Documentação do componente](https://supermedium.com/superframe/components/aabb-collider/)
- [Distribuição npm/CDN — versão 3.2.2 e licença](https://www.jsdelivr.com/package/npm/aframe-aabb-collider-component)
- [API e eventos documentados](https://www.skypack.dev/view/aframe-aabb-collider-component)
- [Diretório comunitário — confirmação A-Frame 1.8.0](https://github.com/c-frame/aframewiki/blob/gh-pages/en/pages/component-directory.md)
