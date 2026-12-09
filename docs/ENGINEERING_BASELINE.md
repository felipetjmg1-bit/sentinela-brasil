# Baseline de engenharia: Sentinela Brasil

> Estado registrado a partir do escopo público do repositório. Não é certificação, aprovação institucional ou validação independente.

## Identificação e maturidade
- **Projeto:** Sentinela Brasil
- **Maturidade observada:** Protótipo funcional demonstrativo local
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/sentinela-brasil

## Escopo verificável
API FastAPI e painel para demonstrar autorização, vault Fernet, ledger SHA-256 e gateway heurístico. Tokens, ativos e integrações são locais/demonstrativos; não é sistema homologado para infraestrutura crítica.

## Arquitetura observável
Python; FastAPI; Fernet; SHA-256; painel web.

## Reprodução
Consulte o [README](../README.md), os manifestos e os documentos de arquitetura. Se o projeto for conceitual, registre os métodos de análise e as referências, sem inventar comandos de runtime.

## Plano mínimo de validação
Executar pytest e instalação limpa; testar autorização negada por padrão, rotação de chaves, integridade do ledger, persistência, rate limiting e threat model.

## Segurança, privacidade e limites
Fernet requer gestão de chaves; hash encadeado não substitui armazenamento inviolável; revisar autenticação, logs e retenção antes de produção.

## Critérios para evolução
- [ ] Requisitos e limites explicitados.
- [ ] Instalação/reprodução documentada.
- [ ] Testes ou ensaios apropriados executados e registrados.
- [ ] Dependências, dados e serviços externos identificados.
- [ ] Riscos de segurança, privacidade e conformidade revisados.
- [ ] Versão, changelog e evidências atualizados.

## Manutenção
Manter este documento sincronizado com o código e a documentação. Separar **conceito**, **simulação**, **protótipo**, **implementação**, **teste** e **validação independente**.
