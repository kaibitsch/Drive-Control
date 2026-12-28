# DriveControl 1.0
PWA em português, sem dependências. Registre turnos e abastecimentos, veja métricas e projeções lineares semanais/mensais. Dados locais no navegador; exporte backup JSON em Ajustes. Não há integração Uber, OCR ou sincronização na nuvem nesta versão. Não use dados de passageiros.

## Publicar no GitHub Pages
1. Crie um repositório novo e envie os arquivos desta pasta para a raiz (incluindo index.html, app.js, sw.js, manifest.webmanifest e icon.png).
2. Settings > Pages > Build and deployment > Deploy from a branch > main / root > Save.
3. Abra o endereço HTTPS exibido em Pages. No Safari do iPhone, Compartilhar > Adicionar à Tela de Início.

O armazenamento é local por navegador e origem. Limpar dados do site pode apagar registros; faça backup em Ajustes. Não há login nem banco remoto. Não publique dados pessoais no repositório. Não inclua senhas ou chaves privadas.

## Cálculos
Bruto/h = faturamento / horas on-line; bruto/km = faturamento / km totais. Combustível estimado = km / consumo informado × preço por litro. Resultado estimado = bruto menos combustível e reserva configurável por km (padrão R$ 0,20, apenas hipótese). Não inclui seguro, IPVA, financiamento e demais custos fixos. Projeção = faturamento no período até hoje / dias corridos decorridos × dias do período; não é garantia e depende de registros completos. Semana começa segunda. Abastecimentos são registrados separadamente, não descontados de novo dos turnos. Consumo informado não é medição automática. Meta padrão R$ 900 ajustável.

Para próxima versão: autenticação e banco Supabase com RLS, OCR com confirmação, integração Uber mediante autorização e disponibilidade. Não coloque client_secret ou service_role no frontend.
