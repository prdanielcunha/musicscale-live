# Regras permanentes para agentes

Para retomar o projeto, consulte [docs/HANDOFF.md](docs/HANDOFF.md). As regras existentes continuam canônicas.

Leia `README.md` e a documentação pertinente antes de editar; preserve o escopo, segurança e fluxo de release do projeto.

## Autoridade comercial MillionsNest — leitura obrigatória

Antes de modificar preços, produtos, serviços, planos, promoções, vitrine, orçamento, checkout ou atendimento comercial, leia a [norma comercial permanente do Hub](https://github.com/prdanielcunha/millionsnest/blob/main/docs/ECOSYSTEM_COMMERCIAL_CATALOG_STANDARD.md). MusicScale Live compartilha identidade, organização, permissões e assinatura MusicScale do Hub. Consulte o catálogo SaaS do Hub (`src/lib/pricingCatalog.ts`) e Stripe efetivo para alterações comerciais; não crie cobrança independente ou altere entitlements. Não há migração deste módulo para o painel Firestore certificada.

Não crie tabelas comerciais paralelas. Preserve contratos existentes, regras de segurança e release deste repositório; valide a fonte vigente e a paridade dos canais. Esta diretriz não autoriza novas cobranças ou mudanças de infraestrutura.
