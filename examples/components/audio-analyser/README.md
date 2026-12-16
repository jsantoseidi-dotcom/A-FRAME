# audio-analyser — análise e bloqueio de implementação

## Resultado

**Não foi criada uma demonstração executável do pacote histórico.** Esta página documenta a análise e a razão para não fixar uma dependência no exemplo.

## Pacote histórico

- Pacote: `aframe-audioanalyser-component`
- Última versão identificada nas fontes secundárias consultadas: `6.1.0`
- Licença indicada: MIT
- Estado de manutenção: abandonado / publicação antiga (cerca de sete anos).
- Compatibilidade atual: não declarada de forma verificável para A-Frame 1.8.0.

A documentação arquivada disponível apresenta inconsistências: um README servido para a série 3.0.x documenta propriedades como `enableBeatDetection`, `enableLevels`, `enableVolume`, `enableWaveform`, `fftSize`, `smoothingTimeConstant` e `src`; outra página de pacote apresenta opções adicionais e nomes de eventos sem hífen. A instalação de browser ali exemplificada refere versões antigas do A-Frame e versões diferentes do próprio pacote. Não é rigoroso transportar essa API para 6.1.0 sem inspecionar o tarball exato e testar a integração.

## Alternativa

- Para áudio posicional e reprodução, usar o componente nativo [sound do A-Frame 1.8.0](https://aframe.io/docs/1.8.0/components/sound.html).
- Para análise de frequência/onda, usar diretamente [Web Audio API — AnalyserNode](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode), ligando-o à fonte de áudio com um fluxo de áudio controlado pela aplicação.

Estas alternativas não replicam automaticamente os dados, eventos ou API do pacote antigo. O áudio nos browsers também pode exigir uma ação explícita do utilizador para iniciar a reprodução.

## Porque não foi fixada uma versão

A versão 6.1.0 e a licença MIT aparecem em índices secundários do npm, mas nesta revisão não foi possível confirmar a partir de uma fonte primária acessível a versão exata do artefacto, o caminho do bundle browser e a matriz de compatibilidade com A-Frame 1.8.0. O diretório comunitário classifica a manutenção como desconhecida e indica apenas compatibilidade antiga (1.2.0).

Não foi, por isso, criado um HTML que carregasse um URL CDN presumido, nem foram copiadas propriedades/eventos de outra versão.

## Estado de validação

**Análise documental; sem demonstração funcional.** Não foram realizados testes em browser. A página `index.html` é apenas um relatório navegável, não uma cena A-Frame nem um teste de áudio.

## Fontes

- [A-Frame Component Directory — audio-analyser](https://github.com/c-frame/aframewiki/blob/gh-pages/en/pages/component-directory.md)
- [A-Frame Registry — entrada Audioanalyser](https://aframe.io/aframe-registry/)
- [README arquivado servido pelo unpkg (série 3.0.x)](https://unpkg.com/aframe-audioanalyser-component@3.0.x/README.md)
- [A-Frame 1.8.0 — sound](https://aframe.io/docs/1.8.0/components/sound.html)
- [MDN — AnalyserNode](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode)
