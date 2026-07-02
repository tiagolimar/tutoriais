Branch Homolog

# tutoriais

## Configuração de chave ssh (GitHub)

Para criar uma chave ed25519, executar:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

---

Rodar o ssh-agent:
```bash
eval $(ssh-agent -s)
```

---

Incluir a chave privada:
```bash
ssh-add ~/.ssh/id_ed25519
```
---

Copiar chave pública no Linux (O conteúdo da chave pública aparecerá no terminal para ser selecionado e copiado.)
```bash
cat ~/.ssh/id_ed25519.pub.
```

---

Adicionar chave no Github

- Abra o Github e vá no ícone de perfil > Settings, no canto superior direito.
- Na barra lateral de configurações do usuário, clique em "SSH and GPG keys".
- Clique no botão "New SSH key"
- No campo "Título", adicione um rótulo descritivo para a nova chave. Por exemplo, se estiver usando seu computador pessoal, você pode -chamar essa chave de "Computador pessoal".
- Cole a chave pública que está na área de transferência no campo "Chave".
- Clique em "Add SSH key" e pronto!

---

Testando Conexão 
```bash
ssh -T git@github.com
```
