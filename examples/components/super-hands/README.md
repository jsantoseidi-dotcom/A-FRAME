# super-hands

Biblioteca comunitária para interações de hover, grab, stretch e drag-and-drop em A-Frame, com controladores, cursor/raycaster ou outros dispositivos de entrada suportados.

- Pacote: `super-hands`
- Versão fixada: `3.0.6`
- Licença do repositório: MIT
- A-Frame usado nesta demonstração: `1.6.0`
- A-Frame Extras: `7.5.0` (fornece `sphere-collider`)
- Demonstração: [abrir index.html](./index.html)

## API usada

A cena usa componentes documentados pelo projeto:

- `super-hands` nos controladores.
- `sphere-collider="objects: .interactable"` para detetar entidades-alvo.
- `hoverable`, `grabbable` e `stretchable` nos cubos.

O projeto descreve os gestos e eventos `hover-start`, `hover-end`, `grab-start`, `grab-end`, `stretch-start` e `stretch-end`.

## Dependências e compatibilidade

Scripts com versões explícitas:

```html
<script src="https://aframe.io/releases/1.6.0/aframe.min.js"></script>
<script>
  delete AFRAME.components["grabbable"];
</script>
<script src="https://cdn.jsdelivr.net/gh/c-frame/aframe-extras@7.5.0/dist/aframe-extras.min.js"></script>
<script src="https://unpkg.com/super-hands@3.0.6/dist/super-hands.min.js"></script>
```

O README do Super Hands contém uma configuração específica para A-Frame 1.5.0 e posteriores: remover o registo nativo de `grabbable` antes de carregar Super Hands. O exemplo publicado usa A-Frame 1.6.0 e A-Frame Extras 7.5.x; aqui foi fixada a versão 7.5.0 para não depender de uma tag flutuante. Não se afirma compatibilidade testada com A-Frame 1.8.0.

A documentação do Super Hands descreve `sphere-collider` como componente de deteção de colisões compatível, fornecido pelo pacote A-Frame Extras. A versão 7.5.0 do Extras é usada aqui em conjunto com a configuração de A-Frame 1.6.0 mostrada no README do Super Hands.

## Como executar

1. Abrir a página num servidor HTTPS ou localhost.
2. Usar um browser com WebXR e um headset/controladores compatíveis.
3. Entrar em VR e aproximar os controladores dos cubos.
4. Experimentar agarrar e esticar os objetos.

Sem controladores VR, esta página não demonstra os gestos de grab/stretch. Não interpretar a simples renderização da cena como validação do componente.

## Estado de validação

**Implementado; validação manual pendente.** As versões, licença, componentes e configuração de compatibilidade foram conferidos nas fontes do projeto e npm. Falta executar num browser WebXR com controladores reais e observar a consola.

## Referências primárias

- [Repositório c-frame/aframe-super-hands-component](https://github.com/c-frame/aframe-super-hands-component)
- [Licença MIT do projeto](https://github.com/c-frame/aframe-super-hands-component/blob/master/LICENSE)
- [Pacote npm super-hands](https://www.npmjs.com/package/super-hands)
- [A-Frame Extras 7.5.0 e compatibilidade](https://github.com/c-frame/aframe-extras)
- [A-Frame 1.6.0](https://aframe.io/releases/1.6.0/aframe.min.js)

## Nota sobre alongpath

O pacote histórico `aframe-alongpath-component@1.0.5` foi também reavaliado nesta revisão. O npm declara GPL-3.0, publicação antiga e dependência de `aframe-curve-component`; o manifesto publicado declara `aframe: ^0.5.0`. A versão 0.1.3 do pacote de curvas também é antiga e está licenciada sob GPL. Não foi criada uma página que alegue compatibilidade com A-Frame 1.8.0. Para trajetos simples, considerar animação nativa; para curvas, usar uma implementação mantida e validada separadamente.
