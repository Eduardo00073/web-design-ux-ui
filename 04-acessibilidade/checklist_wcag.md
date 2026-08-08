# Checklist de Acessibilidade Web (WCAG)

## Nível A (Mínimo)

### Conteúdo
- [ ] Todas as imagens têm `alt` descritivo
- [ ] Vídeos têm legendas/transcrição
- [ ] Conteúdo não depende apenas de cor para transmitir informação
- [ ] Sequência de leitura é lógica

### Navegação
- [ ] Todos os elementos interativos são acessíveis por teclado
- [ ] Foco visível em elementos interativos
- [ ] Sem armadilhas de teclado (pode sair de qualquer elemento)
- [ ] Links têm texto descritivo (não "clique aqui")

### Formulários
- [ ] Todos os campos têm `<label>` associado
- [ ] Erros são identificados claramente
- [ ] Instruções são fornecidas antes dos campos

## Nível AA (Recomendado)

### Contraste
- [ ] Texto normal: razão mínima 4.5:1
- [ ] Texto grande (>18px bold / >24px): razão mínima 3:1
- [ ] Elementos de interface: razão mínima 3:1

### Responsividade
- [ ] Conteúdo funciona em zoom de 200%
- [ ] Layout responsivo sem scroll horizontal
- [ ] Texto pode ser redimensionado até 200%

## Atributos ARIA Essenciais

```html
<!-- Landmarks -->
<nav aria-label="Menu principal">
<main aria-label="Conteúdo principal">

<!-- Estado -->
<button aria-expanded="false">Menu</button>
<div aria-hidden="true">Decorativo</div>

<!-- Descrição -->
<input aria-describedby="ajuda-senha">
<p id="ajuda-senha">Mínimo 8 caracteres</p>

<!-- Live regions -->
<div aria-live="polite">Atualização: 3 novos itens</div>
```
