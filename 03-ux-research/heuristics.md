# 10 Heurísticas de Nielsen — UX Research

## As 10 Heurísticas de Usabilidade

### 1. Visibilidade do Status do Sistema
O sistema deve sempre informar ao usuário o que está acontecendo.

**Exemplo bom**: Barra de progresso ao fazer upload, spinner de loading, toast "Salvo com sucesso!"
**Exemplo ruim**: Upload sem feedback — o usuário não sabe se funcionou.

### 2. Correspondência com o Mundo Real
Use linguagem do usuário, não jargão técnico.

```
❌ "Erro 404 — recurso não encontrado"
✅ "Página não encontrada — verifique o endereço e tente novamente"
```

### 3. Controle e Liberdade do Usuário
Forneça "saída de emergência" para ações acidentais.

**Exemplos**: Botão desfazer, confirmação antes de deletar, breadcrumbs.

### 4. Consistência e Padrões
Mesmas ações sempre funcionam da mesma forma.

**Exemplos**: Ctrl+S sempre salva, ícone de lixeira sempre deleta.

### 5. Prevenção de Erros
Melhor do que boa mensagem de erro é um design que previne o erro.

```html
<!-- Validação inline (previne erro) -->
<input type="email" required placeholder="email@exemplo.com">
<!-- Feedback imediato ao sair do campo -->
```

### 6. Reconhecimento em vez de Memorização
Minimize a carga cognitiva do usuário.

**Exemplos**: Sugestões de autocomplete, mostrar histórico de buscas, ícones familiares.

### 7. Flexibilidade e Eficiência de Uso
Atalhos para usuários experientes.

**Exemplos**: Keyboard shortcuts, acelerador de teclado, modo avançado.

### 8. Estética e Design Minimalista
Não mostre informação irrelevante — cada elemento compete por atenção.

**Regra**: Se pode remover sem perder funcionalidade, remova.

### 9. Ajudar Usuários a Reconhecer, Diagnosticar e Recuperar Erros
Mensagens de erro em linguagem humana com solução.

```
❌ "Erro 500: Internal Server Error"
✅ "Algo deu errado do nosso lado. Tente novamente em alguns instantes. [Tentar novamente]"
```

### 10. Ajuda e Documentação
Documentação deve ser fácil de buscar e focada na tarefa do usuário.

---

## Checklist Rápido de UX

- [ ] O usuário sabe onde está?
- [ ] O usuário sabe o que pode fazer?
- [ ] O usuário sabe o que acabou de acontecer?
- [ ] Erros são prevenidos? Se ocorrem, são claros?
- [ ] A interface é consistente?
- [ ] Há feedback para todas as ações?
