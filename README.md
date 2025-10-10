<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Tienda de Autos — Catálogos (Sedanes, SUVs, Deportivos, Camionetas, Híbridos, Eléctricos, Usados)</title>
  <meta name="description" content="Concesionario de autos. Propietario: RODNEY ANDREE YAPU SUCA. Cada catálogo incluye imágenes, modelos, precios en S/ y $ y botones de contacto." />
  <style>
    :root{--accent:#0ea5a4;--dark:#0f172a;--muted:#64748b;--card:#fff;--bg:#f8fafc}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;margin:0;background:var(--bg);color:var(--dark);line-height:1.45}
    .container{max-width:1200px;margin:0 auto;padding:20px}
    header{background:linear-gradient(90deg,rgba(14,165,164,0.12),rgba(99,102,241,0.06));padding:14px 20px;position:sticky;top:0;z-index:40;border-bottom:1px solid rgba(15,23,42,0.04)}
    .nav{display:flex;align-items:center;gap:12px;justify-content:space-between}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{height:44px;width:44px;border-radius:10px;background:var(--accent);display:flex;align-items:center;justify-content:center;color:white;font-weight:700}
    nav ul{display:flex;gap:10px;align-items:center;list-style:none;margin:0;padding:0}
    nav a{color:var(--dark);text-decoration:none;padding:8px 12px;border-radius:8px;font-weight:600}
    nav a:hover{background:rgba(2,6,23,0.04)}
    .hero{display:grid;grid-template-columns:1fr 360px;gap:24px;align-items:center;padding:26px 0}
    .hero h1{font-size:28px;margin:0 0 8px}
    .hero p{margin:0 0 12px;color:var(--muted)}
    .btn{background:var(--accent);color:white;padding:9px 12px;border-radius:8px;border:0;cursor:pointer;font-weight:700;text-decoration:none;display:inline-block}
    .card-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:16px;margin-top:12px}
    .card{background:var(--card);border-radius:12px;padding:12px;box-shadow:0 6px 14px rgba(2,6,23,0.04);display:flex;flex-direction:column;height:100%}
    .card img{width:100%;height:150px;object-fit:cover;border-radius:8px}
    .card h3{margin:10px 0 6px;font-size:16px}
    .meta-row{display:flex;justify-content:space-between;align-items:center;margin-top:auto}
    .price{font-weight:800}
    .muted{color:var(--muted)}
    section{padding:24px 0;border-bottom:1px solid rgba(15,23,42,0.03)}
    footer{padding:18px 0;color:var(--muted)}
    .contact-buttons{display:flex;gap:8px;margin-top:10px}
    .small{font-size:13px;color:var(--muted)}
    .catalog-header{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:8px}
    @media (max-width:900px){.hero{grid-template-columns:1fr}.nav{padding:0 6px}}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="nav">
        <div class="brand">
          <div class="logo">RA</div>
          <div>
            <div style="font-weight:800">Tienda de Autos</div>
            <div class="small">Inicio — RODNEY ANDREE YAPU SUCA</div>
          </div>
        </div>
        <nav>
          <ul>
            <li><a href="#inicio">Inicio</a></li>
            <li><a href="#modelos">Modelos</a></li>
            <li><a href="#catalogos">Catálogos</a></li>
            <li><a href="#contacto">Contacto</a></li>
            <li><a href="#acerca">Acerca</a></li>
          </ul>
        </nav>
      </div>
    </div>
  </header>

  <main class="container">
    <!-- INICIO -->
    <section id="inicio" class="hero">
      <div>
        <h1>Bienvenido a Tienda de Autos</h1>
        <p>Compra, compara y estrena. Concesionario local con stock seleccionado y garantía. Propietario: <strong>RODNEY ANDREE YAPU SUCA</strong>.</p>
        <div style="display:flex;gap:10px;margin-top:12px">
          <a href="#catalogos" class="btn">Ver catálogos</a>
          <a href="#contacto" class="btn" style="background:transparent;color:var(--accent);border:1px solid rgba(14,165,164,0.18)">Contacto</a>
        </div>
        <p class="small" style="margin-top:10px">Precios mostrados en soles (S/) y dólares ($). Conversión aproximada usada en la página: <strong>1 USD ≈ 3.44 S/</strong>. (Valor tomado de fuentes de mercado). :contentReference[oaicite:1]{index=1}</p>
      </div>

      <aside>
        <div style="background:var(--card);padding:14px;border-radius:10px;box-shadow:0 6px 18px rgba(2,6,23,0.04)">
          <h4 style="margin:0 0 8px">Buscar vehículo</h4>
          <div style="display:flex;gap:8px">
            <input placeholder="Marca o modelo" style="flex:1;padding:8px;border-radius:8px;border:1px solid #e6eef7" />
            <button class="btn">Buscar</button>
          </div>
        </div>
      </aside>
    </section>

    <!-- MODELOS DESTACADOS -->
    <section id="modelos">
      <div class="catalog-header">
        <h2 style="margin:0">Modelos destacados</h2>
        <div class="small muted">Contactos directos debajo de cada modelo</div>
      </div>

      <div class="card-grid">
        <!-- ejemplo: Honda Civic -->
        <div class="card">
          <img src="https://cdn.motor1.com/images/mgl/lb1n6/s1/honda-civic-2022.jpg" alt="Honda Civic">
          <h3>Honda Civic</h3>
          <p class="muted">Sedán • Motor 1.5L • 2024</p>
          <div class="meta-row">
            <div class="price" data-pen="85900">S/ 85,900</div>
            <div>
              <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Consulta%20Honda%20Civic">Correo</a>
              <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
            </div>
          </div>
        </div>

        <div class="card">
          <img src="https://cdn.motor1.com/images/mgl/4Mkkb/s1/toyota-rav4-hybrid.jpg" alt="Toyota RAV4">
          <h3>Toyota RAV4</h3>
          <p class="muted">SUV • Híbrido • 2024</p>
          <div class="meta-row">
            <div class="price" data-pen="129900">S/ 129,900</div>
            <div class="contact-buttons">
              <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Consulta%20Toyota%20RAV4">Correo</a>
              <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
            </div>
          </div>
        </div>

        <div class="card">
          <img src="https://cdn.motor1.com/images/mgl/n0ZZv/s1/tesla-model-3.jpg" alt="Tesla Model 3">
          <h3>Tesla Model 3</h3>
          <p class="muted">Eléctrico • Autonomía ≈ 420 km</p>
          <div class="meta-row">
            <div class="price" data-pen="199900">S/ 199,900</div>
            <div class="contact-buttons">
              <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Consulta%20Tesla%20Model%203">Correo</a>
              <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CATALOGOS (cada catálogo con sus modelos, imágenes y precios en S/ y $) -->
    <section id="catalogos">
      <div class="catalog-header">
        <h2 style="margin:0">Catálogos completos</h2>
        <div class="small muted">Haz click en "Correo" o "WhatsApp" para contactarnos (reemplaza el número WhatsApp por el real).</div>
      </div>

      <!-- SEDANES -->
      <article id="sedanes" style="margin-top:12px">
        <h3>Sedanes</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/lb1n6/s1/honda-civic-2022.jpg" alt="Honda Civic">
            <h3>Honda Civic</h3>
            <p class="muted">1.5L • 2024 • Automático</p>
            <div class="meta-row">
              <div class="price" data-pen="85900">S/ 85,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Honda%20Civic">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/8wG6k/s1/toyota-corolla-2023.jpg" alt="Toyota Corolla">
            <h3>Toyota Corolla</h3>
            <p class="muted">1.8L • 2024 • Económico</p>
            <div class="meta-row">
              <div class="price" data-pen="77900">S/ 77,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Toyota%20Corolla">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/6p2nY/s1/hyundai-elantra-2023.jpg" alt="Hyundai Elantra">
            <h3>Hyundai Elantra</h3>
            <p class="muted">1.6L • 2024 • Confort</p>
            <div class="meta-row">
              <div class="price" data-pen="74900">S/ 74,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Hyundai%20Elantra">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- SUVS -->
      <article id="suvs" style="margin-top:22px">
        <h3>SUVs</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/4Mkkb/s1/toyota-rav4-hybrid.jpg" alt="Toyota RAV4">
            <h3>Toyota RAV4</h3>
            <p class="muted">Híbrido • 2024</p>
            <div class="meta-row">
              <div class="price" data-pen="129900">S/ 129,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Toyota%20RAV4">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/ooeZB/s1/hyundai-tucson-2023.jpg" alt="Hyundai Tucson">
            <h3>Hyundai Tucson</h3>
            <p class="muted">2.0L • 2024</p>
            <div class="meta-row">
              <div class="price" data-pen="97800">S/ 97,800</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Hyundai%20Tucson">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/3k7eL/s1/kia-sportage-2023.jpg" alt="Kia Sportage">
            <h3>Kia Sportage</h3>
            <p class="muted">1.6 Turbo • 2024</p>
            <div class="meta-row">
              <div class="price" data-pen="112500">S/ 112,500</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Kia%20Sportage">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- DEPORTIVOS -->
      <article id="deportivos" style="margin-top:22px">
        <h3>Deportivos</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/0ANqG/s1/ford-mustang-gt.jpg" alt="Ford Mustang">
            <h3>Ford Mustang</h3>
            <p class="muted">V8 • Performance • 2024</p>
            <div class="meta-row">
              <div class="price" data-pen="289900">S/ 289,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Ford%20Mustang">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/4Zb9o/s1/chevrolet-camaro.jpg" alt="Chevrolet Camaro">
            <h3>Chevrolet Camaro</h3>
            <p class="muted">V6 • Deportivo</p>
            <div class="meta-row">
              <div class="price" data-pen="259500">S/ 259,500</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Chevrolet%20Camaro">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/9k1vP/s1/porsche-911.jpg" alt="Porsche 911">
            <h3>Porsche 911</h3>
            <p class="muted">Edición • Gran performance</p>
            <div class="meta-row">
              <div class="price" data-pen="1299000">S/ 1,299,000</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Porsche%20911">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- CAMIONETAS -->
      <article id="camionetas" style="margin-top:22px">
        <h3>Camionetas</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/JyW4p/s1/ford-ranger-2023.jpg" alt="Ford Ranger">
            <h3>Ford Ranger</h3>
            <p class="muted">Diesel • 4x4</p>
            <div class="meta-row">
              <div class="price" data-pen="125000">S/ 125,000</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Ford%20Ranger">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/8XGk2/s1/toyota-hilux.jpg" alt="Toyota Hilux">
            <h3>Toyota Hilux</h3>
            <p class="muted">4x4 • Trabajo pesado</p>
            <div class="meta-row">
              <div class="price" data-pen="159900">S/ 159,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Toyota%20Hilux">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/2b7V4/s1/chevrolet-silverado.jpg" alt="Chevrolet Silverado">
            <h3>Chevrolet Silverado</h3>
            <p class="muted">Carga • Doble cabina</p>
            <div class="meta-row">
              <div class="price" data-pen="189750">S/ 189,750</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Chevrolet%20Silverado">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- HIBRIDOS -->
      <article id="hibridos" style="margin-top:22px">
        <h3>Híbridos</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/JmR1n/s1/toyota-prius-2023.jpg" alt="Toyota Prius">
            <h3>Toyota Prius</h3>
            <p class="muted">Híbrido • Bajo consumo</p>
            <div class="meta-row">
              <div class="price" data-pen="98400">S/ 98,400</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Toyota%20Prius">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/7xKpQ/s1/honda-insight.jpg" alt="Honda Insight">
            <h3>Honda Insight</h3>
            <p class="muted">Híbrido • Familiar</p>
            <div class="meta-row">
              <div class="price" data-pen="112500">S/ 112,500</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Honda%20Insight">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- ELECTRICOS -->
      <article id="electricos" style="margin-top:22px">
        <h3>Eléctricos</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/n0ZZv/s1/tesla-model-3.jpg" alt="Tesla Model 3">
            <h3>Tesla Model 3</h3>
            <p class="muted">Autonomía ≈ 420 km</p>
            <div class="meta-row">
              <div class="price" data-pen="199900">S/ 199,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Tesla%20Model%203">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/ppZzB/s1/nissan-leaf.jpg" alt="Nissan Leaf">
            <h3>Nissan Leaf</h3>
            <p class="muted">Compacto eléctrico • Cero emisiones</p>
            <div class="meta-row">
              <div class="price" data-pen="109000">S/ 109,000</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Nissan%20Leaf">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/6bY2Q/s1/audi-e-tron.jpg" alt="Audi e-tron">
            <h3>Audi e-tron</h3>
            <p class="muted">SUV Eléctrico • Lujo</p>
            <div class="meta-row">
              <div class="price" data-pen="389000">S/ 389,000</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Audi%20e-tron">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- USADOS CERTIFICADOS -->
      <article id="usados" style="margin-top:22px">
        <h3>Usados Certificados</h3>
        <div class="card-grid">
          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/oo1ad/s1/used-hatch.jpg" alt="Hatch 2019">
            <h3>Hatch 2019</h3>
            <p class="muted">Buen estado • 60,000 km</p>
            <div class="meta-row">
              <div class="price" data-pen="42500">S/ 42,500</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Hatch%202019">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/2bQ2k/s1/used-suv.jpg" alt="SUV 2018">
            <h3>SUV 2018</h3>
            <p class="muted">Revisado • Garantía 6 meses</p>
            <div class="meta-row">
              <div class="price" data-pen="78900">S/ 78,900</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=SUV%202018">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>

          <div class="card">
            <img src="https://cdn.motor1.com/images/mgl/4fG0n/s1/used-sedan.jpg" alt="Sedan 2020">
            <h3>Sedan 2020</h3>
            <p class="muted">Bajo kilometraje • Único dueño</p>
            <div class="meta-row">
              <div class="price" data-pen="89000">S/ 89,000</div>
              <div>
                <a class="btn" href="mailto:ryapusuca@gmail.com?subject=Sedan%202020">Correo</a>
                <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
              </div>
            </div>
          </div>
        </div>
      </article>

    </section>

    <!-- CONTACTO -->
    <section id="contacto">
      <h2>Contacto</h2>
      <div style="display:grid;grid-template-columns:1fr 320px;gap:20px">
        <div style="background:var(--card);padding:12px;border-radius:12px;box-shadow:0 6px 14px rgba(2,6,23,0.04)">
          <form>
            <label class="small">Nombre completo</label>
            <input style="width:100%;padding:8px;margin:6px 0;border-radius:8px;border:1px solid #e6eef7" placeholder="Tu nombre" />
            <label class="small">Correo</label>
            <input style="width:100%;padding:8px;margin:6px 0;border-radius:8px;border:1px solid #e6eef7" placeholder="tu@ejemplo.com" />
            <label class="small">Mensaje</label>
            <textarea style="width:100%;padding:8px;margin:6px 0;border-radius:8px;border:1px solid #e6eef7" rows="5" placeholder="Cuéntanos lo que buscas"></textarea>
            <div style="display:flex;gap:8px">
              <button class="btn" type="button">Enviar (no funcional)</button>
              <a class="btn" href="mailto:ryapusuca@gmail.com">Enviar por correo</a>
            </div>
            <p class="small muted" style="margin-top:8px">Nota: formulario no funcional — usa el correo o WhatsApp para contacto directo.</p>
          </form>
        </div>

        <aside style="background:var(--card);padding:12px;border-radius:12px;box-shadow:0 6px 14px rgba(2,6,23,0.04)">
          <h3>Información</h3>
          <p><strong>Propietario:</strong> RODNEY ANDREE YAPU SUCA</p>
          <p><strong>Email:</strong> <a href="mailto:ryapusuca@gmail.com">ryapusuca@gmail.com</a></p>
          <p><strong>Teléfono:</strong> +51 9XXXXXXXX (reemplazar por número real)</p>
          <p><strong>Dirección:</strong> Lima, Perú</p>
          <div style="margin-top:10px">
            <a class="btn" href="mailto:ryapusuca@gmail.com">Enviar correo</a>
            <a class="btn" href="https://wa.me/519XXXXXXXX" target="_blank">WhatsApp</a>
          </div>
        </aside>
      </div>
    </section>

    <!-- ACERCA -->
    <section id="acerca">
      <h2>Acerca</h2>
      <p class="muted">Tienda de Autos es un concesionario local dedicado a ofrecer vehículos nuevos y usados con transparencia y servicio postventa. Fundado por <strong>RODNEY ANDREE YAPU SUCA</strong>.</p>
    </section>
  </main>

  <footer class="container">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:12px">
      <div>
        <strong>Tienda de Autos</strong>
        <div class="small muted">© 2025 — Propietario: RODNEY ANDREE YAPU SUCA</div>
      </div>
      <div class="small muted">Hecho con ❤️</div>
    </div>
  </footer>

  <script>
    // Conversión S/ -> $ (aprox.) — tasa configurable.
    // Tasa usada: 1 USD ≈ 3.44 S/
    // Fuentes de referencia online consultadas para la tasa: XE / Yahoo Finance (Oct 10, 2025). :contentReference[oaicite:2]{index=2}
    const PEN_PER_USD = 3.44;

    // convierto y muestro dólares a partir del atributo data-pen (S/).
    document.querySelectorAll('.price').forEach(el => {
      const pen = Number(el.getAttribute('data-pen'));
      if (!isNaN(pen)) {
        const usd = (pen / PEN_PER_USD);
        // formato con separador de miles
        const penFmt = pen.toLocaleString('es-PE');
        const usdFmt = usd.toLocaleString('en-US', {maximumFractionDigits:0});
        el.innerHTML = `S/ ${penFmt} — $ ${usdFmt}`;
      }
    });

    // Mejoras UX: enlaces mailto prellenados (ya incluidos en HTML)
    // Nota: reemplaza '519XXXXXXXX' por el número real de WhatsApp para que funcione.
  </script>
</body>
</html>
