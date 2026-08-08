# Teoria das Cores para Web Design

## Psicologia das Cores

| Cor | Emoção | Uso |
|-----|--------|-----|
| Vermelho | Urgência, paixão | CTA, alertas |
| Laranja | Entusiasmo | CTA secundário |
| Amarelo | Atenção | Avisos |
| Verde | Saúde, sucesso | Confirmações |
| Azul | Confiança | Corporativo |
| Roxo | Luxo | Premium |
| Preto | Elegância | Premium |

## Por que usar HSL?

```css
/* RGB — difícil ajustar */
color: rgb(99, 102, 241);

/* HSL — intuitivo! */
color: hsl(238, 84%, 67%);
/*         ^    ^    ^
           H    S    L
           matiz sat. lum. */
```

## Criando Paleta com HSL

```css
:root {
  --blue-50:  hsl(220, 90%, 96%);
  --blue-300: hsl(220, 80%, 75%);
  --blue-500: hsl(220, 75%, 55%);  /* base */
  --blue-700: hsl(220, 70%, 38%);
  --blue-900: hsl(220, 65%, 22%);
}
```

## Esquemas de Cores

- **Monocromático**: mesma matiz, diferentes luminosidades
- **Complementar**: 180° opostos no círculo (azul + amarelo)
- **Análogo**: cores vizinhas (azul, violeta, roxo)
- **Triádico**: 120° de distância (vermelho, verde, azul)

## Contraste — WCAG 2.1

| Nível | Texto normal | Texto grande |
|-------|-------------|-------------|
| AA | 4.5:1 | 3:1 |
| AAA | 7:1 | 4.5:1 |

```css
/* Alto contraste OK */
background: hsl(238, 84%, 57%);
color: white;  /* ~5.5:1 ratio */
```
