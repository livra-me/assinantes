# RCF · Registro estático de assinantes

Versão documental 1. Escopo de consulta. A publicação deste contrato não cria uma assinatura, uma API, uma autoridade emissora nem uma base operacional. Nenhum dado real pode ser colocado em Git, no site de documentação, em histórico, artefatos, exemplos, logs, issues ou revisões. A aprovação de implantação exige decisão posterior.

## Responsabilidades

R1. O cliente autenticado DEVE apenas consultar e validar um direito destinado à sua conta. O plano anual tem base USD 12 e o mensal USD 3. Os dois dispensam compartilhamento e cota durante a vigência comprovada. A plataforma externa responde pela transação. Um emissor independente autorizado responde por comprovar a origem, associar a conta, emitir, retificar, revogar e retirar registros. Nenhum desses serviços está presumido disponível. Não incluir cadastro, painel, checkout, webhook, assinatura automática, chaves privadas ou escrita de cliente neste repositório.

## Contrato lógico privado

R2. O conteúdo protegido de cada evento DEVE conter exclusivamente os oito campos seguintes. Nomes, tipos e semântica são comuns a todas as plataformas. Campos desconhecidos, repetidos, nulos ou ausentes invalidam o objeto. Não confundir datas comerciais e data de publicação.

| Campo | Regra |
|---|---|
| sujeito | Pseudônimo opaco aleatório com pelo menos 128 bits de entropia, limitado a um vínculo. Sem UID, e-mail ou hash simples desses dados. |
| assinadoEm | Instante de contratação informado pela origem autorizada. |
| inicio | Primeiro instante coberto, inclusivo. |
| fim | Primeiro instante fora da cobertura, exclusivo e posterior ao início. |
| modalidade | mensal ou anual, sem deduzir duração por contagem fixa de dias. |
| plataforma | Código de enumeração homologada e versionada, sem conta, vendedor, cliente ou referência financeira. Lista inicialmente vazia. |
| evento | Identificador técnico aleatório único de pelo menos 128 bits, imutável por transação e distinto do localizador público. |
| efetivadoEm | Instante efetivo da transação confirmado pela origem. A criação de pedido ou publicação não o substitui. |

R3. Instantes DEVEM ser datas civis válidas UTC no perfil RFC 3339 com segundos, sufixo Z e precisão fixa de segundos. Exigir assinadoEm ≤ efetivadoEm ≤ emissão do lote e inicio < fim. Nunca conceder antes de efetivadoEm. Renovação é outro evento. Não inferir intervalo, somar dias ou prorrogar vencimento. Reentrega do mesmo evento idêntico é idempotente. Divergência exige quarentena e correção autorizada. Coberturas coincidentes não se somam. Uma única projeção vigente por vínculo contém o evento eleito pela autoridade. Ambiguidade bloqueia a confirmação.

## Consulta distribuída proposta

R4. A consulta DEVE depender de uma vinculação segura entre a conta e um localizador opaco aleatório de pelo menos 192 bits, exclusivo por titular e contexto, renovável e entregue fora da superfície pública por meio ainda sujeito a homologação. Vincular também a chave de abertura ao titular. Exigir prova de associação verificada, separada do objeto de oito campos. A posse de URL ou sessão Google isolada não comprova assinatura. Proibir derivação pública de UID, segredo comum no aplicativo, dados em parâmetros, vínculo reversível público e consulta por lista de usuários. Sem solução aprovada de vinculação, entrega de chave, troca de dispositivo e recuperação, manter distribuição desativada.

R5. A projeção estática DEVE admitir réplicas HTTPS autorizadas e uma raiz assinada de tamanho limitado, igual para todos. Usar identificador da edição monotônico, versão do esquema, ambiente, audiência, emissão, expiração, versão de chaves e compromisso de integridade do índice. Cada edição é completa e imutável. Consultar por caminho calculado do localizador, usando os dois primeiros pares hexadecimais de seu resumo SHA-256 como partições e o resumo inteiro como nome de folha. O resumo apenas distribui caminhos. Exigir folha cifrada de tamanho padronizado e prova de inclusão vinculada à raiz, ou prova autenticada de ausência. Um 404 não prova inexistência. Não listar titulares, partições ocupadas ou nomes de folhas. O índice privado de evento para edição e localização fica somente sob custódia do emissor. Sem varredura, consulta de vizinhos ou download integral.

R6. A consulta individual DEVE limitar-se a uma raiz de até 16 KiB e uma resposta de até 64 KiB incluindo prova, antes e depois da descompressão. Permitir uma repetição em réplica autorizada apenas em falha transitória, sem misturar edições. Prazo total de 10 s. Validar tipos, UTF-8, limites, domínio, destino e versão. Somente leitura HTTPS sem cookies, referenciador, tokens ou redirecionamentos. Restringir origens e CORS por plataforma. Não confiar no CORS para confidencialidade. Analisar exposição de IP, frequência e correlação de caminho em CDN e registros de acesso. Bloquear distribuição se esses riscos não forem mitigados.

R7. O emissor DEVE preparar a edição fora do Git público, validar todas as provas, publicar folhas antes da raiz e trocar o apontador de forma atômica. Rotacionar localizadores e recifrar sempre que a análise de correlação exigir. Remover revogados da projeção vigente. Invalidar réplicas e caches, expirar edições anteriores e guardar a correspondência de rastreio apenas em ambiente privado por prazo justificado. Falha parcial mantém a última edição íntegra somente até expirar. Correção ou retorno a conteúdo anterior exige edição superior. Nunca retroceder contador.

## Autenticidade, vigência e falhas

R8. A distribuição DEVE proteger confidencialidade e autenticidade separadamente. Exigir cifragem autenticada por destinatário e assinatura assimétrica de origem com bibliotecas auditadas. Candidatos padronizados são [JWE](https://www.rfc-editor.org/rfc/rfc7516) e [JWS](https://www.rfc-editor.org/rfc/rfc7515). Fixar perfil, algoritmos permitidos, formatos, audiência, identificador de chave, ambiente e bytes assinados antes de operação. Exigir raiz de confiança previamente incorporada por canal independente, rotação assinada, revogação e custódia separada. Rejeitar algoritmo livre, assinatura ausente, chave autodeclarada, URL de chave remota e qualquer divergência. O cliente não detém segredo de assinatura do emissor. Assinatura e hash isolados não ocultam dados.

R9. Antes de cada benefício pago o cliente DEVE revalidar online a edição vigente, o vínculo, a chave, a assinatura, a prova, a integridade e a janela temporal. Usar referência de tempo online confiável, independente do relógio local e comprovada em homologação. Raiz válida por no máximo 300 segundos desde emissão. Rejeitar instante futuro, edição abaixo da última aceita, edição igual com compromisso diferente, revogação ou expiração no instante da resposta. Uma janela residual de até 300 segundos para propagação de revogação exige aprovação explícita. Ausência de garantia de tempo, frescor ou não repetição mantém o acesso pago indisponível. HTTPS, cache e cliente modificável não oferecem garantia antifraude global.

R10. A decisão DEVE separar vigente, futura, vencida, revogada, ausência comprovada, integridade inválida e consulta inconclusiva. Acesso ilimitado somente quando vigente. Falha de rede, ausência sem prova, relógio incerto ou edição incompleta nunca equivalem a vencimento. Descartar resposta após saída ou troca de conta. Não registrar conteúdo, localizador, chaves ou diagnóstico individual. Oferecer nova consulta e acesso gratuito nas regras próprias sem débito silencioso.

## Privacidade e aceite

R11. O responsável DEVE tratar pseudônimos, caminhos e dados cifrados potencialmente vinculáveis como dados pessoais para avaliação de risco. Aplicar a [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm), em especial arts. 5º, 6º, 7º, 9º, 12, 15–18, 33, 37, 46 e 48, conforme aplicáveis. Documentar controlador, operadores, finalidade, hipótese legal por operação, transparência, retenção, direitos do titular, transferência internacional, acesso mínimo, eliminação em réplicas e resposta a incidentes. Exigir avaliação de impacto e teste de reidentificação como condição interna. Não há declaração de conformidade jurídica antecipada. Se restar exposição pessoal ou sensível, vetar a publicação, inclusive cifrada.

R12. A homologação futura DEVE comprovar com casos sintéticos a leitura limitada por titular, recusa de chave ou conta trocada, assinatura alterada, edição obsoleta, relógio regressivo, ausência, revogação, início inclusivo, fim exclusivo, divergência de réplicas, expurgo e descontinuação. Exigir evidência de permissão do hospedeiro, limites de uso, privacidade e revisão independente. A única superfície aprovada agora é documentação pública sem registros, emissor, segredo ou mecanismo operacional.
