<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jugos Don | Frescura Natural</title>
    <style>
        :root {
            --naranja-don: #E06C00;
            --verde-don: #7BB31F;
            --blanco: #ffffff;
            --gris-claro: #f8f9fa;
            --text-color: #333;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--gris-claro);
            color: var(--text-color);
        }

        /* Estilos del Encabezado */
        header {
            background-image: linear-gradient(135deg, #fce8ac 0%, #ffcf71 100%);
            color: white;
            padding: 3rem 2rem;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.07);
        }

        .header-logo {
            background-color: white;
            padding: 10px;
            border-radius: 5px;
            display: inline-block;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .header-logo h1 {
            color: #552912;
            margin: 0;
            font-size: 2.2rem;
            font-weight: 800;
        }
        .header-logo .leaf {
            color: var(--verde-don);
        }
        
        .slogan {
            color: #552912;
            font-style: italic;
            font-weight: bold;
            margin-top: 15px;
        }

        /* Contenedor principal */
        .container {
            max-width: 900px;
            margin: auto;
            padding: 20px;
        }

        /* Caja de Promoción */
        .promo-box {
            background: white;
            border-left: 5px solid var(--verde-don);
            padding: 20px;
            margin-bottom: 25px;
            border-radius: 12px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            text-align: center;
        }
        .promo-box b {
            color: var(--verde-don);
            font-size: 1.1em;
        }

        /* Títulos de sección */
        .section-title {
            text-align: center;
            color: #552912;
            margin-bottom: 30px;
            font-size: 1.8rem;
        }

        /* Grid del menú */
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        /* Cartas de Jugo Estilizadas */
        .jugo-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
            transition: transform 0.2s ease-in-out;
            display: flex;
            flex-direction: column;
            text-align: center;
        }

        .jugo-card:hover {
            transform: translateY(-3px);
        }

        /* Cabeceras de carta basadas en tus etiquetas */
        .jugo-header { padding: 10px 0; color: white; }
        .head-naranja { background-color: #f7a94a; }
        .head-chinola { background-color: #b1cc1f; }
        .head-limon { background-color: #92be1f; }
        .head-remolacha { background-color: #ae1f4e; }
        .head-tamarindo { background-color: #ae7a4e; }

        .jugo-brand { font-size: 0.9em; font-weight: bold; text-transform: uppercase; letter-spacing: 1px; }
        .jugo-flavor { font-size: 1.6em; margin: 0; font-weight: 800; }
        .jugo-avena { font-size: 1em; font-weight: normal; font-style: italic;}

        .jugo-body { padding: 20px; flex-grow: 1; }
        .slogan-jugo { color: #666; font-style: italic; font-size: 0.9em; margin-bottom: 15px;}
        
        /* Lista de características de tu etiqueta */
        .caracteristicas { list-style: none; padding: 0; margin: 0; text-align: center; font-size: 0.85em; }
        .caracteristicas li::before { content: "✓ "; color: var(--verde-don); }

        .price-tag {
            display: inline-block;
            background: var(--verde-don);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            margin-top: 15px;
            font-size: 1.1em;
        }

        /* Botón de WhatsApp */
        .whatsapp-section {
            text-align: center;
            margin: 40px 0;
        }
        .btn-whatsapp {
            display: inline-block;
            background-color: #25D366;
            color: white;
            text-align: center;
            padding: 18px 30px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.2rem;
            box-shadow: 0 5px 15px rgba(37, 211, 102, 0.3);
            transition: background-color 0.2s;
        }
        .btn-whatsapp:hover {
            background-color: #1ebe57;
        }

        /* Información de contacto */
        .info-contacto {
            background: #552912;
            color: #fce8ac;
            padding: 30px;
            margin-top: 50px;
            border-radius: 12px;
            font-size: 0.95rem;
            text-align: center;
        }
        .info-contacto h3 { margin-top: 0; color: white; }
        .info-contacto p { margin: 8px 0; }
        .info-contacto .whatsapp-direct { color: #25D366; font-weight: bold; text-decoration: none; }

        /* Media Queries para celulares */
        @media (max-width: 600px) {
            .header-logo h1 { font-size: 1.8rem; }
            .section-title { font-size: 1.5rem; }
            .btn-whatsapp { font-size: 1.1rem; padding: 15px 20px; width: 100%; box-sizing: border-box;}
        }
    </style>
</head>
<body>

<header>
    <div class="header-logo">
        <h1>Jugo <span class="leaf">Don</span></h1>
    </div>
    <p class="slogan">"Natural que se siente"</p>
</header>

<div class="container">
    
    <section class="promo-box">
        <h3>🚀 ¡Hacemos envíos a domicilio!</h3>
        <p>Disfruta tu jugo sin salir de casa. Llevamos tu pedido después de <b>RD$200</b>.</p>
    </section>

    <h2 class="section-title">Elige tu Sabor Favorito</h2>
    
    <div class="menu-grid">
        
        <div class="jugo-card">
            <div class="jugo-header head-naranja">
                <div class="jugo-brand">JUGO DON</div>
                <div class="jugo-flavor">Naranja</div>
                <div class="jugo-avena">con avena</div>
            </div>
            <div class="jugo-body">
                <p class="slogan-jugo">Energía que llena</p>
                <ul class="caracteristicas">
                    <li>100% natural</li>
                    <li>Hecho hoy</li>
                    <li>Sin químicos</li>
                </ul>
                <span class="price-tag">RD$60</span>
            </div>
        </div>

        <div class="jugo-card">
            <div class="jugo-header head-chinola">
                <div class="jugo-brand">JUGO DON</div>
                <div class="jugo-flavor">Chinola</div>
            </div>
            <div class="jugo-body">
                <p class="slogan-jugo">Sabor tropical intenso</p>
                <ul class="caracteristicas">
                    <li>100% natural</li>
                    <li>Hecho hoy</li>
                    <li>Sin químicos</li>
                </ul>
                <span class="price-tag">RD$60</span>
            </div>
        </div>

        <div class="jugo-card">
            <div class="jugo-header head-limon">
                <div class="jugo-brand">JUGO DON</div>
                <div class="jugo-flavor">Limón</div>
            </div>
            <div class="jugo-body">
                <p class="slogan-jugo">Refresca tu día</p>
                <ul class="caracteristicas">
                    <li>100% natural</li>
                    <li>Hecho hoy</li>
                    <li>Sin químicos</li>
                </ul>
                <span class="price-tag">RD$60</span>
            </div>
        </div>

        <div class="jugo-card">
            <div class="jugo-header head-remolacha">
                <div class="jugo-brand">JUGO DON</div>
                <div class="jugo-flavor">Remolacha</div>
                <div class="jugo-avena">con avena</div>
            </div>
            <div class="jugo-body">
                <p class="slogan-jugo">Nutrición que se siente</p>
                <ul class="caracteristicas">
                    <li>100% natural</li>
                    <li>Hecho hoy</li>
                    <li>Sin químicos</li>
                </ul>
                <span class="price-tag">RD$60</span>
            </div>
        </div>

        <div class="jugo-card">
            <div class="jugo-header head-tamarindo">
                <div class="jugo-brand">JUGO DON</div>
                <div class="jugo-flavor">Tamarindo</div>
            </div>
            <div class="jugo-body">
                <p class="slogan-jugo">Dulce y ácido perfecto</p>
                <ul class="caracteristicas">
                    <li>100% natural</li>
                    <li>Hecho hoy</li>
                    <li>Sin químicos</li>
                </ul>
                <span class="price-tag">RD$60</span>
            </div>
        </div>

        <div class="jugo-card">
            <div class="jugo-header head-naranja">
                <div class="jugo-brand">JUGO DON</div>
                <div class="jugo-flavor">Naranja</div>
            </div>
            <div class="jugo-body">
                <p class="slogan-jugo">Refrescante y natural</p>
                <ul class="caracteristicas">
                    <li>100% natural</li>
                    <li>Hecho hoy</li>
                    <li>Sin químicos</li>
                </ul>
                <span class="price-tag">RD$50</span>
            </div>
        </div>
    </div>

    <section class="whatsapp-section">
        <h3>¿Ya sabes cuál quieres?</h3>
        <a href="https://wa.me/18092167582?text=Hola%20Jugos%20Don!%20Me%20gustaría%20hacer%20un%20pedido.%20¿Cuál%20es%20el%20menú%20de%20hoy?" class="btn-whatsapp">
            📱 Escríbenos por WhatsApp para pedir
        </a>
    </section>

    <div class="info-contacto">
        <h3>📍 Ubicación y Contacto</h3>
        <p><b>Dirección:</b> Calle Hermana Mirabal #108, Los Guaricanos, Villa Mella (Al lado del Colmado Amanty).</p>
        <p><b>WhatsApp:</b> <a href="https://wa.me/18092167582" class="whatsapp-direct">(809) 216-7582</a></p>
        <p><b>Correo:</b> yogenny.rf@gmail.com</p>
        <p style="margin-top: 20px; font-size: 0.8em; opacity: 0.7;">Jugos Don - Contenido Neto 460ml</p>
    </div>
</div>

</body>
</html>

