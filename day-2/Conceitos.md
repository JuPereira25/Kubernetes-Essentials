### kubectl attach
Conecta o terminal a um processo que já está em execução dentro de um container, permitindo acompanhar sua entrada e saída (stdin/stdout).

**Exemplo:**
```bash
kubectl attach -it meu-pod
```

### kubectl exec
Executa um novo processo dentro de um container em execução, permitindo acessar o terminal, executar comandos Linux e realizar troubleshooting.

**Exemplo:**
```bash
kubectl exec -it meu-pod -- /bin/bash
```

**Diferença principal:**
- `attach`: conecta-se a um processo já existente.
- `exec`: inicia um novo processo dentro do container.
