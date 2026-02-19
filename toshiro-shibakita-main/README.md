Docker: Utilização prática no cenário de Microsserviços
Denilson Bonatti, Instrutor - Digital Innovation One

Muito se tem falado de containers e consequentemente do Docker no ambiente de desenvolvimento. Mas qual a real função de um container no cenários de microsserviços? Qual a real função e quais exemplos práticos podem ser aplicados no dia a dia? Essas são algumas das questões que serão abordadas de forma prática pelo Expert Instructor Denilson Bonatti nesta Live Coding. IMPORTANTE: Agora nossas Live Codings acontecerão no canal oficial da dio._ no YouTube. Então, já corre lá e ative o lembrete! Pré-requisitos: Conhecimentos básicos em Linux, Docker e AWS.


# 🐳 Sistema Toshiro Shibakita - Arquitetura de Microsserviços

## 📋 Descrição
Implementação moderna do projeto original, aplicando:
- Arquitetura de microsserviços
- Docker Compose para orquestração
- Multi-stage builds
- Variáveis de ambiente
- Health checks
- Banco de dados MySQL persistente

## 🚀 Como Executar

### Pré-requisitos
- Docker 20.10+
- Docker Compose 2.0+
- Git

### Instalação Rápida
```bash
git clone https://github.com/alesmsantos/toshiro-shibakita-melhorado
cd toshiro-shibakita-melhorado
make up

Acesse:
Frontend: http://localhost:8080

Backend API: http://localhost:3000

Banco de Dados: localhost:3306

🏗️ Arquitetura
https://docs/architecture.png

🔧 Melhorias Implementadas
✅ Separação em microsserviços

✅ Banco de dados isolado

✅ Health checks automáticos

✅ Variáveis de ambiente

✅ Volumes persistentes

✅ Scripts de automação


📊 Testes
make test
./check-health.sh

📝 Licença
MIT

---

### **📌 CHECKLIST FINAL**

- [ ] Fork do repositório original
- [ ] Estrutura de pastas organizada
- [ ] Dockerfile multi-stage implementado
- [ ] docker-compose.yml completo
- [ ] Banco de dados com dados de exemplo
- [ ] Aplicação PHP melhorada
- [ ] Scripts de automação (Makefile)
- [ ] Script de verificação de saúde
- [ ] Variáveis de ambiente configuradas
- [ ] README.md documentado
- [ ] Testes realizados
- [ ] Push para seu GitHub

---

### **💡 Dicas Extras**

1. **Para AWS**: Crie um `Dockerfile.aws` com otimizações específicas
2. **Adicione métricas**: Implemente Prometheus para monitoramento
3. **CI/CD**: Crie `.github/workflows/docker.yml` para deploy automático
4. **Segurança**: Use `docker scan` para verificar vulnerabilidades
5. **Backup**: Adicione script de backup do banco

```bash
# Exemplo de backup automático
docker exec toshiro-db mysqldump -u app_user -puserpass toshiro_db > backup_$(date +%Y%m%d).sql

