# Preso-em-casa

```html
<style>
    /* Configurações Globais e Fundo Estendido de Nuvens */
    body {
        margin: 0;
        padding: 0;
        background-image: url('https://f4.bcbits.com/img/a3224247211_16.jpg');
        background-size: cover;
        background-repeat: repeat;
        background-attachment: fixed;
        background-position: center;
        font-family: 'Press Start 2P', cursive;
        color: #000000;
        font-size: 11px;
        line-height: 1.8;
    }

    /* --- 1. CABEÇALHO DO BLOG --- */
    .blog-header {
        display: block;
        text-align: center;
        padding: 30px 20px;
        background-color: rgba(255, 255, 255, 0.85);
        border-bottom: 6px double #ff0000;
    }

    .logo-top {
        max-width: 100px;
        height: auto;
        margin: 0 auto 10px auto;
        display: block;
    }

    .blog-title {
        color: #ff0000;
        font-size: 26px;
        margin: 10px 0;
        text-shadow: 4px 4px #e0e0e0;
        letter-spacing: -2px;
    }

    .logo-bottom {
        max-width: 350px;
        width: 100%;
        height: auto;
        margin: 10px auto 0 auto;
        display: block;
    }

    /* --- 2. LAYOUT EM DUAS COLUNAS (Estilo Blog antigo) --- */
    .main-layout {
        max-width: 1000px;
        margin: 30px auto;
        display: flex;
        gap: 20px;
        padding: 0 15px;
    }

    /* Coluna Esquerda: Posts */
    .content-area {
        flex: 2;
    }

    /* Coluna Direita: Barra Lateral */
    .sidebar-area {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 20px;
    }

    /* Caixas de Conteúdo (Estilo Janela Antiga) */
    .post-container, .widget-container {
        background-color: rgba(255, 255, 255, 0.95);
        border: 3px solid #ff0000;
        box-shadow: 6px 6px 0px #cccccc;
        padding: 20px;
        margin-bottom: 25px;
    }

    .post-title, .widget-title {
        background-color: #efefef;
        padding: 8px;
        border: 2px solid #000;
        margin-top: 0;
        margin-bottom: 20px;
        font-size: 11px;
        color: #000;
        text-align: left;
    }

    /* --- 3. ESTILOS DE TEXTO E PERSONAGENS --- */
    .post-content p {
        margin-bottom: 15px;
        word-wrap: break-word;
    }

    .char-card {
        background-color: rgba(0, 0, 0, 0.05);
        border: 1px dashed #555;
        padding: 12px;
        margin: 15px 0;
    }

    /* Layout Lado a Lado */
    .trolls-section, .kids-section {
        display: flex;
        gap: 20px;
        align-items: flex-start;
    }

    .trolls-text-list, .kids-text-list {
        flex: 1.2;
    }

    .trolls-image-box, .kids-image-box {
        flex: 0.8;
        background-color: #fff;
        border: 3px dashed #ff0000;
        padding: 10px;
        text-align: center;
    }

    .trolls-full-img, .kids-full-img {
        width: 100%;
        height: auto;
        image-rendering: pixelated;
    }

    /* Cores dos Textos */
    .tc-aradia { color: #a10000; }
    .tc-tavros { color: #a15000; }
    .tc-sollux { color: #a1a100; }
    .tc-karkat { color: #ff0000; }
    .tc-nepeta { color: #416600; }
    .tc-kanaya { color: #008141; }
    .tc-terezi { color: #008282; }
    .tc-vriska { color: #005682; }
    .tc-equius { color: #000056; }
    .tc-gamzee { color: #2b0057; }
    .tc-eridan { color: #6a0dad; }
    .tc-feferi { color: #ff007f; }

    .highlight-blue { color: #00b2df; }
    .highlight-pink { color: #ff00ff; }
    .highlight-red { color: #ff0000; }
    .highlight-green { color: #3ab915; }
    .highlight-purple { color: #6a0dad; }

    /* --- 4. MIDIAS E LINKS DO POST --- */
    .image-box {
        background-color: #fff;
        border: 2px solid #ff0000;
        padding: 15px;
        margin: 20px auto;
        display: inline-block;
        text-align: center;
    }

    .karkat-img, .dave-img {
        max-width: 180px;
        height: auto;
        image-rendering: pixelated;
    }

    .official-link {
        display: block;
        color: #000000;
        background-color: #ffff00;
        padding: 12px;
        text-decoration: none;
        border: 2px solid #000000;
        box-shadow: 4px 4px 0px #000000;
        text-align: center;
        margin: 20px 0;
        font-size: 10px;
    }

    .official-link:hover {
        background-color: #ff0000;
        color: #fff;
    }

    /* --- 5. INTERAÇÕES DA BARRA LATERAL --- */
    .btn-interact {
        display: block;
        width: 100%;
        background-color: #eee;
        color: #ff0000;
        border: 2px solid #ff0000;
        padding: 10px;
        font-family: 'Press Start 2P', cursive;
        font-size: 9px;
        cursor: pointer;
        margin-bottom: 10px;
        box-shadow: 3px 3px 0px #ccc;
        text-align: center;
    }

    .btn-interact:hover {
        background-color: #ff0000;
        color: #fff;
    }

    .status-gif {
        color: #ff3333;
        font-size: 9px;
        text-align: center;
        margin-top: 15px;
    }

    /* Footer GIF Area */
    .footer-gif-container {
        text-align: center;
        padding: 20px;
        margin-top: 20px;
    }

    .footer-gif {
        max-width: 250px;
        height: auto;
        border: 4px ridge #ff0000;
    }
</style>

<div class="post-container">
    <h2 class="post-title">🚨 UPDATE TOTALMENTE FINO: OS GUARDS / PROTETORES DA GALERA!! 🚨</h2>
    
    <div class="post-content">
        <p>genteee dpois de falar do mestre das rimas dave strider nois n pode fikar sem falar de kem cuida dssa glr!!! ou tenta né kkkkkk vo posta aki a foto secreta dles q axei perdida num forum bem obscuro flw xd</p>
        
        <div class="image-box">
            <img src="https://share.google/CTyo3IngpFy9eBjVb" alt="Os Protetores brabos" class="kids-full-img">
            <p>▲ OS COROAS Q MANDAM NO PEDAÇO!!! ▲</p>
        </div>

        <hr style="border: 1px dashed #ff0000; margin: 20px 0;">

        <p>separa ae q cada um tem seu responsavel bem bizarro kkkk se liga nas cores de cada um pra n se perder:</p>

        <div class="char-card">
            <p><span class="highlight-blue">**[PAI EGBERT]**</span> o kra eh LITERALMENTE vidrado em tortas e akeles palhaços super assustadores??¿¿ mt eskesito mano!! msm assim o quarto dele eh xeio dsses boneco medonho mas ele eh moh bom pai e fika dando uns presente pro john (pena q o john axa mto paia as coisa kkkkkk) sempre usa terno e gravata msm dentro de ksa!!</p>
        </div>

        <div class="char-card">
            <p><span class="highlight-pink">**[MÃE LALONDE]**</span> a mae da rose eh mó fina, rica e vive bebendo uns drink maluko numa taça o dia todo... a relaçao dlas eh pura ironia e mto passivo-agressiva kkkkk se comunicam por puro sarcasmo e uns papo de mago das trevas e magias ocultas!! =⁠-⁠O</p>
        </div>

        <div class="char-card">
            <p><span class="highlight-green">**[VOVÔ HARLEY]**</span> o vovo ja faleceu mas ele era um p*ta explorador brabo d+ q empalhou um monte de bixo esquisito na ksa dela na ilha!! dexa o Becquerel (o dog com poders espaciais mt apelao) tomando conta de tdo pra ela n fikar sozinha!!</p>
        </div>

        <hr style="border: 1px dashed #ff0000; margin: 20px 0;">

        <blockquote style="background-color: #efefef; border: 3px solid #ff0000; padding: 15px; margin: 20px 0; box-shadow: 4px 4px 0px #cccccc;">
            <h3 style="color: #ff0000; margin-top: 0; font-size: 11px; text-align: center;">*⁠\⁠0⁠/⁠* O CARA MAIS MEGA ULTRA SUPREMO E IRADO DA INTERNET: BRO STRIDER!!! O⁠_⁠o</h3>
            
            <p>pqp glr agr papo serio de verdade aki.... o q eh o protetor do <span class="highlight-red">**Dave**</span>???? o lendario **BRO STRIDER** eh simplemente o auge do estilo, do SWAG total e da ironia moderna!!!!! B-D</p>
            
            <p>o kra vive com akeles oculos escuros pontudos icónicos que NUNCA SAEM DO ROSTO nem fud*ndo!! ele eh um DJ profissional super foda, faz umas batalha de rima com ironia suprema e coleciona uns boneco de ventriloco mt bizarro (os lendarios Cal Puppets) so de zueira pela pura ironia kkkkkkk</p>
            
            <p>e o mais insano de tudo: o kra treina o dave fazendo **BATALHA DE ESPADA NINJA REAL NO TETO DO APARTAMENTO** la em houston, texas!!! isso msm o kra corre tanto q desafia as lei da gravidade bixo!!! nao tem absolutamente NINGUEM mais descolado, frio, calculista e maneiro na blogosfera inteira q o Bro. o cara exala a pura essencia dos anos 2000 mt mitologico, impossivel n axar ele fodastico!!!!! ⚔️滑</p>
            
            <div class="image-box" style="text-align: center; margin-top: 15px;">
                <img src="https://share.google/2fLkTU6oPNk9DpRCw" alt="Bro Strider GIF" class="kids-full-img" style="max-width: 100%; height: auto;">
            </div>
        </blockquote>

        <hr style="border: 1px dashed #ff0000; margin: 20px 0;">

        <div class="char-card" style="background-color: #fffacd; border: 2px dashed #ff0000;">
            <h3 style="color: #ff0000; text-align: center; font-size: 12px; text-shadow: 1px 1px #fff;">💖 HORA DOS SURTOS: TEORIAS & SHIPPS!! 🛸</h3>
            
            <p>Mano, mudando de assunto RAPIDAO pq eu to com mta coisa na kabeça!!! oq vcs tao achando dssa loucura do SBURB??? tp assim, as timelines tao ficando mto zoadas e eu juro q to fazendo altos mapas mentais aki no paint kkkkk a minha teoria principal eh q os trolls (akele povo cinza alienigena chato q n para de mandar msg) LITERALMENTE criaram o universo dos kids no jogo dles?! mind = BLOWN total 💥</p>
            
            <p>e falando em trolls... PELO AMOR DE DEUS os shipps tao me destruindo!!! <span class="highlight-purple">**Rosemary**</span> (Rose x Kanaya) eh puro ouro e a gnt sabe, meta de relacionamento vampirico da moda real oficial ✨ MAS vamo falar do elefante na sala: <span class="highlight-red">**DAVEKAT**</span>. o karkat xingando o dave de td q eh nome o tempo inteiro so prova o qnto ele eh tsundere!!! eu shippo d+ e vcs n pdm me impedir kkkkkk dexa nos coments os shipps q vcs mais amam plsssss!!!!</p>

            <div class="image-box" style="text-align: center; border-color: #ff0000; background-color: #efefef;">
                <p style="font-weight: bold; color: #ff0000;">(EU SURTANDO COM A LORE DE HOMESTUCK ATÉ 4 DA MANHÃ VEYR:)</p>
                <img src="https://media.tenor.com/mO3hGZDEzE0AAAAC/homestuck-karkat.gif" alt="Gif do Karkat surtando e gritando no computador" class="karkat-img">
            </div>
        </div>

    </div>
</div>

```
