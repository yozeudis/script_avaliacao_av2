-- ==========================================
-- 0. REMOÇÃO DE TABELAS EXISTENTES (CASO NECESSÁRIO)
-- ==========================================
DROP TABLE IF EXISTS noticia_tag CASCADE;
DROP TABLE IF EXISTS comentario CASCADE;
DROP TABLE IF EXISTS curtida_noticia CASCADE;
DROP TABLE IF EXISTS midia_noticia CASCADE;
DROP TABLE IF EXISTS historico_revisao CASCADE;
DROP TABLE IF EXISTS noticia CASCADE;
DROP TABLE IF EXISTS jornalista CASCADE;
DROP TABLE IF EXISTS tag CASCADE;
DROP TABLE IF EXISTS categoria CASCADE;
DROP TABLE IF EXISTS usuario CASCADE;

-- Remoção dos ENUMs caso já existam
DROP TYPE IF EXISTS tipo_midia_enum;
DROP TYPE IF EXISTS status_noticia_enum;
DROP TYPE IF EXISTS tipo_perfil_enum;

-- ==========================================
-- CRIAÇÃO DOS TIPOS ENUM
-- ==========================================
CREATE TYPE tipo_perfil_enum AS ENUM ('LEITOR', 'JORNALISTA', 'EDITOR', 'ADMIN');
CREATE TYPE status_noticia_enum AS ENUM ('RASCUNHO', 'EM_REVISAO', 'PUBLICADA', 'ARQUIVADA', 'REJEITADA');
CREATE TYPE tipo_midia_enum AS ENUM ('IMAGEM', 'VIDEO', 'AUDIO', 'INFOGRAFICO');

-- ==========================================
-- 1. TABELA: usuario
-- ==========================================
CREATE TABLE usuario (
    id_usuario SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    senha_hash VARCHAR(255) NOT NULL,
    data_nascimento DATE NOT NULL,
    tipo_perfil tipo_perfil_enum NOT NULL,
    data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_usuario_email UNIQUE (email)
);

-- ==========================================
-- 2. TABELA: categoria
-- ==========================================
CREATE TABLE categoria (
    id_categoria SERIAL PRIMARY KEY,
    nome_categoria VARCHAR(100) NOT NULL,
    descricao VARCHAR(255),
    slug VARCHAR(100) NOT NULL,

    CONSTRAINT uq_categoria_slug UNIQUE (slug)
);

-- ==========================================
-- 3. TABELA: tag
-- ==========================================
CREATE TABLE tag (
    id_tag SERIAL PRIMARY KEY,
    nome_tag VARCHAR(50) NOT NULL,

    CONSTRAINT uq_tag_nome_tag UNIQUE (nome_tag)
);

-- ==========================================
-- 4. TABELA: jornalista
-- ==========================================
CREATE TABLE jornalista (
    id_jornalista SERIAL PRIMARY KEY,
    fk_usuario INT NOT NULL,
    registro_profissional VARCHAR(50) NOT NULL,
    biografia TEXT,
    especialidade VARCHAR(100),

    CONSTRAINT uq_jornalista_usuario UNIQUE (fk_usuario),
    CONSTRAINT uq_jornalista_registro_profissional UNIQUE (registro_profissional),
    CONSTRAINT fk_jornalista_usuario FOREIGN KEY (fk_usuario) REFERENCES usuario(id_usuario) ON DELETE CASCADE
);

-- ==========================================
-- 5. TABELA: noticia
-- ==========================================
CREATE TABLE noticia (
    id_noticia SERIAL PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    subtitulo VARCHAR(255),
    conteudo_texto TEXT NOT NULL,
    status status_noticia_enum NOT NULL,
    fk_jornalista INT NOT NULL,
    fk_categoria INT NOT NULL,
    data_publicacao TIMESTAMP,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_noticia_jornalista FOREIGN KEY (fk_jornalista) REFERENCES jornalista(id_jornalista) ON DELETE CASCADE,
    CONSTRAINT fk_noticia_categoria FOREIGN KEY (fk_categoria) REFERENCES categoria(id_categoria) ON DELETE CASCADE
);

-- ==========================================
-- 6. TABELA: historico_revisao
-- ==========================================
CREATE TABLE historico_revisao (
    id_historico_revisao SERIAL PRIMARY KEY,
    fk_noticia INT NOT NULL,
    fk_usuario INT NOT NULL,
    observacao_revisao TEXT,
    status_aplicado status_noticia_enum NOT NULL,
    data_alteracao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_historico_revisao_noticia FOREIGN KEY (fk_noticia) REFERENCES noticia(id_noticia) ON DELETE CASCADE,
    CONSTRAINT fk_historico_revisao_usuario FOREIGN KEY (fk_usuario) REFERENCES usuario(id_usuario) ON DELETE CASCADE
);

-- ==========================================
-- 7. TABELA: midia_noticia
-- ==========================================
CREATE TABLE midia_noticia (
    id_midia_noticia SERIAL PRIMARY KEY,
    fk_noticia INT NOT NULL,
    tipo_midia tipo_midia_enum NOT NULL,
    url_arquivo VARCHAR(500) NOT NULL,
    legenda VARCHAR(255),
    data_upload TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_midia_noticia_noticia FOREIGN KEY (fk_noticia) REFERENCES noticia(id_noticia) ON DELETE CASCADE
);

-- ==========================================
-- 8. TABELA: curtida_noticia
-- ==========================================
CREATE TABLE curtida_noticia (
    id_curtida_noticia SERIAL PRIMARY KEY,
    fk_noticia INT NOT NULL,
    fk_usuario INT NOT NULL,
    data_reacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_curtida_noticia_noticia FOREIGN KEY (fk_noticia) REFERENCES noticia(id_noticia) ON DELETE CASCADE,
    CONSTRAINT fk_curtida_noticia_usuario FOREIGN KEY (fk_usuario) REFERENCES usuario(id_usuario) ON DELETE CASCADE
);

-- ==========================================
-- 9. TABELA: comentario
-- ==========================================
CREATE TABLE comentario (
    id_comentario SERIAL PRIMARY KEY,
    fk_noticia INT NOT NULL,
    fk_usuario INT NOT NULL,
    texto_comentario TEXT NOT NULL,
    data_publicacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ativo BOOLEAN DEFAULT TRUE,

    CONSTRAINT fk_comentario_noticia FOREIGN KEY (fk_noticia) REFERENCES noticia(id_noticia) ON DELETE CASCADE,
    CONSTRAINT fk_comentario_usuario FOREIGN KEY (fk_usuario) REFERENCES usuario(id_usuario) ON DELETE CASCADE
);

-- ==========================================
-- 10. TABELA: noticia_tag
-- ==========================================
CREATE TABLE noticia_tag (
    fk_noticia INT NOT NULL,
    fk_tag INT NOT NULL,

    CONSTRAINT pk_noticia_tag PRIMARY KEY (fk_noticia, fk_tag),
    CONSTRAINT fk_noticia_tag_noticia FOREIGN KEY (fk_noticia) REFERENCES noticia(id_noticia) ON DELETE CASCADE,
    CONSTRAINT fk_noticia_tag_tag FOREIGN KEY (fk_tag) REFERENCES tag(id_tag) ON DELETE CASCADE
);


-- ==========================================
-- SCRIPT DE INSERÇÃO DIDÁTICA (DADOS REALISTAS)
-- ==========================================

-- 1. USUARIO
INSERT INTO usuario (nome, email, senha_hash, data_nascimento, tipo_perfil) VALUES
('Ana Souza', 'ana.admin@gnews.com', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', '1988-04-12', 'ADMIN'),
('Carlos Silva', 'carlos.editor@gnews.com', '$2y$10$8kR5vN2m1L0p9Q3w5e6r7u8i9o0p1a2s3d4f5g6h7j8k9l0z1x2c3v', '1982-09-23', 'EDITOR'),
('Beatriz Lima', 'beatriz.jornalista@gnews.com', '$2y$10$3vB2nM1k9L8j7H6g5f4d3s2a1p0o9i8u7y6t5r4e3w2q1z0x9c8v7b', '1991-07-15', 'JORNALISTA'),
('Daniel Oliveira', 'daniel.jornalista@gnews.com', '$2y$10$5tG7bN4m2V1c0x9z8l7k6j5h4g3f2d1s0a9p8o7i6u5y4t3r2e1w0q', '1989-11-30', 'JORNALISTA'),
('Elena Rocha', 'elena.jornalista@gnews.com', '$2y$10$1qA2z3W4s5X6c7D8f9V0gHjKlPoIuYtReWqAsDfGhJkLzXcVbNm', '1993-02-18', 'JORNALISTA'),
('Felipe Santos', 'felipe.leitor@email.com', '$2y$10$9p0O9i8U7y6T5r4E3w2Q1a0S9d8F7g6H5j4K3l2Z1x0C9v8B7n6M5', '1998-06-05', 'LEITOR'),
('Gabriela Costa', 'gabriela.leitora@email.com', '$2y$10$4bN5m6L7k8J9h0G1f2D3s4A5p6O7i8U9y0T1r2E3w4Q5a6S7d8F9g', '1995-12-09', 'LEITOR'),
('Hugo Almeida', 'hugo.editor@gnews.com', '$2y$10$7z8x9c0v1b2n3m4L5k6J7h8G9f0D1s2A3p4O5i6U7y8T9r0E1w2Q3', '1984-03-27', 'EDITOR'),
('Isabela Martins', 'isabela.leitora@email.com', '$2y$10$2w3e4r5t6y7u8i9o0p1a2s3d4f5g6h7j8k9l0z1x2c3v4b5n6m7k8', '1997-08-14', 'LEITOR'),
('João Pereira', 'joao.leitor@email.com', '$2y$10$6m5n4b3v2c1x0z9l8k7j6h5g4f3d2s1a0p9o8i7u6y5t4r3e2w1q0', '1990-10-02', 'LEITOR');

-- 2. CATEGORIA
INSERT INTO categoria (nome_categoria, descricao, slug) VALUES
('Política', 'Cobertura dos poderes executivo, legislativo e judiciário.', 'politica'),
('Economia', 'Mercado financeiro, indicadores econômicos e negócios.', 'economia'),
('Tecnologia', 'Inovação, inteligência artificial, startups e segurança digital.', 'tecnologia'),
('Esportes', 'Campeonatos nacionais, internacionais e modalidades olímpicas.', 'esportes'),
('Ciência e Saúde', 'Pesquisas científicas, medicina e bem-estar.', 'ciencia-e-saude'),
('Cultura e Arte', 'Cinema, música, literatura e eventos culturais.', 'cultura-e-arte'),
('Internacional', 'Geopolítica e principais acontecimentos ao redor do mundo.', 'internacional'),
('Educação', 'Ensino básico, universidades, vestibulares e políticas educacionais.', 'educacao'),
('Meio Ambiente', 'Sustentabilidade, clima e preservação ambiental.', 'meio-ambiente'),
('Cidades', 'Cotidiano urbano, mobilidade e serviços públicos locais.', 'cidades');

-- 3. TAG
INSERT INTO tag (nome_tag) VALUES
('InteligenciaArtificial'),
('MercadoFinanceiro'),
('Sustentabilidade'),
('FutebolBrasileiro'),
('Inovacao'),
('SaudePublica'),
('Eleicoes'),
('Startups'),
('Clima'),
('EducacaoDigital');

-- 4. JORNALISTA
INSERT INTO jornalista (fk_usuario, registro_profissional, biografia, especialidade) VALUES
(3, 'MTB-PR-10234', 'Jornalista investigativa com 10 anos de experiência em cobertura tecnológica e inovação.', 'Tecnologia'),
(4, 'MTB-SP-20456', 'Analista econômico e repórter especializado em finanças públicas e mercado de capitais.', 'Economia'),
(5, 'MTB-RJ-30789', 'Repórter de ciência, meio ambiente e políticas de saúde coletiva.', 'Ciência e Saúde');

-- 5. NOTICIA
INSERT INTO noticia (titulo, subtitulo, conteudo_texto, status, fk_jornalista, fk_categoria, data_publicacao) VALUES
('Avanços em Inteligência Artificial Transformam o Setor de Saúde', 'Novos algoritmos auxiliam diagnósticos precoces em hospitais públicos.', 'Pesquisadores apresentaram hoje uma plataforma baseada em aprendizado de máquina capaz de identificar padrões em exames de imagem com alta precisão...', 'PUBLICADA', 1, 3, CURRENT_TIMESTAMP - INTERVAL '2 days'),
('Taxa Básica de Juros Mantém Estabilidade Após Reunião do Comitê', 'Analistas projetam cenário de controle inflacionário para o próximo trimestre.', 'O comitê de política monetária decidiu por unanimidade manter a taxa básica de juros, destacando a importância do equilíbrio fiscal...', 'PUBLICADA', 2, 2, CURRENT_TIMESTAMP - INTERVAL '1 day'),
('Descoberta Nova Espécie de Flora Nativa na Mata Atlântica', 'Expedição científica catalogou plantas raras em área de preservação no Paraná.', 'Biólogos de universidades federais anunciaram o registro inédito de uma espécie endêmica durante monitoramento ambiental...', 'PUBLICADA', 3, 9, CURRENT_TIMESTAMP - INTERVAL '12 hours'),
('Startups Brasileiras Atraem Recorde de Investimentos no Semestre', 'Setores de fintech e agrotech lideram captação de recursos estrangeiros.', 'Levantamento trimestral aponta crescimento de 28% no aporte de capital de risco em empresas emergentes nacionais...', 'PUBLICADA', 1, 3, CURRENT_TIMESTAMP - INTERVAL '6 hours'),
('Campanha Nacional de Vacinação Amplia Faixa Etária de Atendimento', 'Postos de saúde funcionarão em horário estendido neste sábado.', 'O Ministério da Saúde divulgou o novo calendário de imunização visando aumentar a cobertura vacinal em todo o território...', 'PUBLICADA', 3, 5, CURRENT_TIMESTAMP - INTERVAL '3 hours'),
('Reforma Tributária Entra em Nova Fase de Regulamentação', 'Comissões parlamentares debatem alíquotas específicas para o setor de serviços.', 'Os grupos de trabalho iniciaram nesta semana as audiências públicas para definir as regras de transição...', 'EM_REVISAO', 2, 1, NULL),
('Olimpíadas Escolares Reúnem Mais de Cinco Mil Estudantes', 'Competição incentiva prática esportiva e integração entre escolas públicas.', 'A cerimônia de abertura contou com delegações de todos os estados e apresentações culturais...', 'PUBLICADA', 1, 4, CURRENT_TIMESTAMP - INTERVAL '4 days'),
('Novo Programa de Bolsas Incentiva Pesquisa em Energias Limpas', 'Edital destinará recursos para projetos de hidrogênio verde e energia solar.', 'Instituições de fomento lançaram chamada pública voltada a pesquisadores de pós-graduação...', 'RASCUNHO', 3, 8, NULL),
('Festival Internacional de Cinema Divulga Lista de Selecionados', 'Produções independentes latino-americanas ganham destaque na mostra principal.', 'A curadoria do evento anunciou os 40 longas-metragens que disputarão os prêmios desta edição...', 'PUBLICADA', 1, 6, CURRENT_TIMESTAMP - INTERVAL '5 days'),
('Plano de Mobilidade Urbana Prevê Corredores Exclusivos de Ônibus', 'Obras devem reduzir em até 30% o tempo de deslocamento nos horários de pico.', 'A prefeitura apresentou o cronograma de intervenções viárias para o próximo ano...', 'ARQUIVADA', 2, 10, CURRENT_TIMESTAMP - INTERVAL '10 days');

-- 6. HISTORICO_REVISAO
INSERT INTO historico_revisao (fk_noticia, fk_usuario, observacao_revisao, status_aplicado) VALUES
(1, 2, 'Texto revisado e fontes científicas confirmadas. Aprovado para publicação.', 'PUBLICADA'),
(2, 2, 'Dados econômicos conferidos junto ao boletim oficial.', 'PUBLICADA'),
(3, 8, 'Ajuste realizado no título para maior clareza jornalística.', 'PUBLICADA'),
(4, 2, 'Números do levantamento validados. Liberado para capa.', 'PUBLICADA'),
(5, 8, 'Confirmados os horários de funcionamento das unidades de saúde.', 'PUBLICADA'),
(6, 2, 'Solicitada inclusão de contraponto da associação comercial antes de publicar.', 'EM_REVISAO'),
(7, 8, 'Revisão ortográfica concluída com sucesso.', 'PUBLICADA'),
(8, 3, 'Rascunho inicial salvo aguardando divulgação oficial do edital.', 'RASCUNHO'),
(9, 2, 'Lista de filmes conferida com a assessoria do festival.', 'PUBLICADA'),
(10, 8, 'Matéria arquivada após atualização do cronograma pela prefeitura.', 'ARQUIVADA');

-- 7. MIDIA_NOTICIA
INSERT INTO midia_noticia (fk_noticia, tipo_midia, url_arquivo, legenda) VALUES
(1, 'IMAGEM', 'https://cdn.gnews.com/midia/ia-saude-diagnostico.jpg', 'Pesquisadores analisam exames com auxílio de inteligência artificial.'),
(1, 'INFOGRAFICO', 'https://cdn.gnews.com/midia/infografico-ia-hospitais.png', 'Evolução do uso de IA em hospitais brasileiros.'),
(2, 'IMAGEM', 'https://cdn.gnews.com/midia/banco-central-reuniao.jpg', 'Sede do Banco Central onde ocorreu a reunião do comitê.'),
(3, 'IMAGEM', 'https://cdn.gnews.com/midia/flora-mata-atlantica.jpg', 'Registro fotográfico da nova espécie catalogada na reserva.'),
(4, 'INFOGRAFICO', 'https://cdn.gnews.com/midia/investimentos-startups-2026.png', 'Distribuição de investimentos por segmento tecnológico.'),
(5, 'IMAGEM', 'https://cdn.gnews.com/midia/campanha-vacinacao.jpg', 'Atendimento durante o dia nacional de mobilização.'),
(6, 'VIDEO', 'https://cdn.gnews.com/midia/sessao-comissao-tributaria.mp4', 'Trecho da audiência pública sobre regulamentação tributária.'),
(7, 'IMAGEM', 'https://cdn.gnews.com/midia/abertura-olimpiadas-escolares.jpg', 'Desfile das delegações estudantis na abertura dos jogos.'),
(9, 'IMAGEM', 'https://cdn.gnews.com/midia/festival-cinema-cartaz.jpg', 'Sala principal de exibição do festival internacional.'),
(10, 'AUDIO', 'https://cdn.gnews.com/midia/entrevista-secretario-mobilidade.mp3', 'Entrevista exclusiva sobre o novo plano viário.');

-- 8. CURTIDA_NOTICIA
INSERT INTO curtida_noticia (fk_noticia, fk_usuario) VALUES
(1, 6),
(1, 7),
(1, 9),
(2, 10),
(2, 6),
(3, 7),
(3, 9),
(4, 6),
(5, 10),
(9, 7);

-- 9. COMENTARIO
INSERT INTO comentario (fk_noticia, fk_usuario, texto_comentario, ativo) VALUES
(1, 6, 'Excelente reportagem! A tecnologia realmente tem salvado vidas na medicina.', TRUE),
(1, 7, 'Muito importante ver pesquisas nacionais avançando nessa área.', TRUE),
(2, 10, 'Análise muito clara sobre os impactos da taxa de juros no consumo.', TRUE),
(3, 9, 'Que notícia maravilhosa para a conservação da nossa biodiversidade!', TRUE),
(4, 6, 'O ecossistema de inovação no Brasil está cada vez mais maduro.', TRUE),
(5, 10, 'Ótimo serviço de utilidade pública informando os horários estendidos.', TRUE),
(7, 7, 'O incentivo ao esporte na escola transforma o futuro dos jovens.', TRUE),
(9, 9, 'Ansiosa para assistir às produções selecionadas deste ano!', TRUE),
(2, 6, 'Vale acompanhar os próximos indicadores de inflação.', TRUE),
(3, 10, 'Parabéns aos pesquisadores envolvidos na expedição.', TRUE);

-- 10. NOTICIA_TAG
INSERT INTO noticia_tag (fk_noticia, fk_tag) VALUES
(1, 1),
(1, 5),
(1, 6),
(2, 2),
(3, 3),
(3, 9),
(4, 5),
(4, 8),
(5, 6),
(8, 3);


-- ==========================================
-- 11. CONSULTAS DE VALIDAÇÃO (TESTE RÁPIDO)
-- ==========================================

-- 1. Testar tabela usuario
SELECT * FROM usuario;

-- 2. Testar tabela categoria
SELECT * FROM categoria;

-- 3. Testar tabela tag
SELECT * FROM tag;

-- 4. Testar tabela jornalista
SELECT * FROM jornalista;

-- 5. Testar tabela noticia
SELECT * FROM noticia;

-- 6. Testar tabela historico_revisao
SELECT * FROM historico_revisao;

-- 7. Testar tabela midia_noticia
SELECT * FROM midia_noticia;

-- 8. Testar tabela curtida_noticia
SELECT * FROM curtida_noticia;

-- 9. Testar tabela comentario
SELECT * FROM comentario;

-- 10. Testar tabela noticia_tag
SELECT * FROM noticia_tag;
