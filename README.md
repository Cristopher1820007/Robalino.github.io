# Robalino.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistemas de Información</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        :root {
            --verde-oscuro: #1b5e20;
            --verde-medio: #388e3c;
            --verde-claro: #e8f5e9;
            --verde-suave: #f1f8e9;
            --texto: #1f2d1f;
        }

        body {
            background: linear-gradient(135deg, var(--verde-claro), #ffffff);
            font-family: 'Segoe UI', Arial, sans-serif;
            color: var(--texto);
            margin: 0;
            padding: 0;
        }

        header {
            background: linear-gradient(90deg, var(--verde-oscuro), var(--verde-medio));
            color: white;
            padding: 60px 20px;
            text-align: center;
        }

        .navbar {
            background-color: var(--verde-medio) !important;
            box-shadow: 0 2px 8px rgba(0,0,0,0.15);
        }

        .section-card {
            background-color: var(--verde-suave);
            border: 1px solid #dce8d5;
            border-radius: 16px;
            padding: 24px;
            margin: 24px 0;
            box-shadow: 0 4px 12px rgba(0,0,0,0.06);
        }

        .hero-card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 6px 20px rgba(0,0,0,0.08);
        }

        .btn-success {
            background-color: var(--verde-medio);
            border-color: var(--verde-medio);
        }

        .btn-success:hover {
            background-color: var(--verde-oscuro);
            border-color: var(--verde-oscuro);
        }

        .img-cover {
            object-fit: cover;
            height: 250px;
            width: 100%;
        }

        footer {
            background-color: var(--verde-oscuro);
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 30px;
        }

        .bottom-left {
            position: fixed;
            bottom: 20px;
            left: 20px;
            width: 120px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.15);
        }

        @media (max-width: 576px) {
            header {
                padding: 36px 16px;
            }

            .section-card {
                padding: 16px;
            }

            .btn {
                width: 100%;
                margin-bottom: 10px;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">Soluciones TI</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="menu">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#inicio">Inicio</a></li>
                    <li class="nav-item"><a class="nav-link" href="#quienes-somos">Quiénes Somos</a></li>
                    <li class="nav-item"><a class="nav-link" href="#servicios">Servicios</a></li>
                    <li class="nav-item"><a class="nav-link" href="#registro-desarrolladores">Registro</a></li>
                    <li class="nav-item"><a class="nav-link" href="#contacto">Contacto</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <header>
        <h1 class="display-5 fw-bold">Soluciones Tecnológicas Integrales</h1>
        <p class="lead">Diseñamos experiencias digitales eficientes, modernas y accesibles para cada proyecto.</p>
    </header>

    <main class="container py-4">
        <section id="inicio" class="section-card">
            <div class="row align-items-center">
                <div class="col-lg-7">
                    <h2 class="text-center text-lg-start">Inicio</h2>
                    <p>Bienvenido a nuestro catálogo digital para la gestión de servicios y soporte técnico. Este proyecto reúne soluciones tecnológicas adaptadas a las necesidades de los usuarios, con un enfoque práctico y visualmente moderno.</p>
                    <div class="d-flex flex-wrap gap-2 justify-content-center justify-content-lg-start">
                        <a href="#servicios" class="btn btn-success">Ver Servicios</a>
                        <a href="#contacto" class="btn btn-outline-success">Contáctanos</a>
                    </div>
                </div>
                <aside class="col-lg-5 mt-3 mt-lg-0">
                    <div class="hero-card">
                        <h5 class="text-success">Atención integral</h5>
                        <p>Gestionamos soporte, organización de información y acompañamiento tecnológico con enfoque en resultados.</p>
                    </div>
                </aside>
            </div>
        </section>

        <section id="quienes-somos" class="section-card">
            <h2 class="text-center mb-4">Quiénes Somos</h2>
            <div class="row align-items-center">
                <article class="col-md-6">
                    <p>Somos un equipo dedicado al desarrollo de sistemas de información que facilitan la gestión de servicios tecnológicos. Nuestro trabajo está enfocado en ofrecer herramientas digitales claras, seguras y fáciles de usar para empresas y usuarios.</p>
                    <p>Destacamos la innovación, la accesibilidad y la calidad en cada solución que implementamos.</p>
                </article>
                <aside class="col-md-6">
                    <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=900&q=80" class="img-fluid rounded shadow img-cover" alt="Equipo trabajando en tecnología">
                </aside>
            </div>
        </section>

        <section id="servicios" class="section-card">
            <h2 class="text-center mb-4">Servicios</h2>
            <div class="row">
                <div class="col-md-6 col-lg-3 mb-3">
                    <div class="card h-100 p-3 m-2 shadow-sm">
                        <h5 class="card-title">Gestión de tickets</h5>
                        <p class="card-text">Organización eficiente de solicitudes de soporte.</p>
                        <a href="#" class="btn btn-success">Más info</a>
                    </div>
                </div>
                <div class="col-md-6 col-lg-3 mb-3">
                    <div class="card h-100 p-3 m-2 shadow-sm">
                        <h5 class="card-title">Catálogo digital</h5>
                        <p class="card-text">Visualización ordenada de productos y servicios.</p>
                        <a href="#" class="btn btn-success">Más info</a>
                    </div>
                </div>
                <div class="col-md-6 col-lg-3 mb-3">
                    <div class="card h-100 p-3 m-2 shadow-sm">
                        <h5 class="card-title">Asistencia remota</h5>
                        <p class="card-text">Soporte técnico en tiempo real.</p>
                        <a href="#" class="btn btn-success">Más info</a>
                    </div>
                </div>
                <div class="col-md-6 col-lg-3 mb-3">
                    <div class="card h-100 p-3 m-2 shadow-sm">
                        <h5 class="card-title">Consultoría</h5>
                        <p class="card-text">Asesoría en sistemas de información.</p>
                        <a href="#" class="btn btn-success">Más info</a>
                    </div>
                </div>
            </div>
            <div class="mt-4 text-center">
                <iframe class="img-fluid rounded shadow" width="100%" height="315" src="https://www.youtube-nocookie.com/embed/NLvcamk5yiM?si=d64RqSq4BVRaFy1-" title="Video explicativo" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
            </div>
        </section>

        <section id="registro-desarrolladores" class="section-card">
            <h2 class="text-center mb-4">Base de Registro de Desarrolladores</h2>
            <div class="row">
                <div class="col-lg-5 mb-4">
                    <div class="card p-4 shadow-sm">
                        <h4 class="mb-3 text-success">Ingresar Datos</h4>
                        <form id="formRegistro">
                            <div class="mb-3">
                                <label class="form-label" for="inputNombre">Nombre</label>
                                <input type="text" class="form-control" id="inputNombre" placeholder="Escribe el nombre completo" required>
                            </div>
                            <div class="mb-3">
                                <label class="form-label" for="selectCategoria">Categoría</label>
                                <select class="form-select" id="selectCategoria" required>
                                    <option value="" disabled selected>Elige una opción...</option>
                                    <option value="Frontend">Frontend</option>
                                    <option value="Backend">Backend</option>
                                    <option value="Fullstack">Fullstack</option>
                                </select>
                            </div>
                            <div class="mb-3">
                                <label class="form-label" for="txtDescripcion">Descripción</label>
                                <textarea class="form-control" id="txtDescripcion" rows="3" placeholder="Agrega una descripción detallada..." required></textarea>
                            </div>
                            <button type="submit" class="btn btn-success w-100">Guardar Registro</button>
                        </form>
                    </div>
                </div>

                <div class="col-lg-7">
                    <div class="card p-4 shadow-sm h-100">
                        <div class="d-flex justify-content-between align-items-center mb-3">
                            <h4 class="text-success m-0">Registros en Base de Datos</h4>
                            <button class="btn btn-outline-danger btn-sm" id="btnBorrarTodo">Borrar Todo</button>
                        </div>
                        <div class="table-responsive">
                            <table class="table table-striped table-hover align-middle">
                                <thead class="table-dark">
                                    <tr>
                                        <th>Nombre</th>
                                        <th>Categoría</th>
                                        <th>Descripción</th>
                                    </tr>
                                </thead>
                                <tbody id="tablaRegistros"></tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="contacto" class="section-card">
            <h2 class="text-center mb-4">Contacto</h2>
            <div class="row">
                <div class="col-lg-7">
                    <form>
                        <div class="mb-3">
                            <input type="text" class="form-control" placeholder="Nombre">
                        </div>
                        <div class="mb-3">
                            <input type="email" class="form-control" placeholder="Correo electrónico">
                        </div>
                        <div class="mb-3">
                            <input type="text" class="form-control" placeholder="Asunto">
                        </div>
                        <div class="mb-3">
                            <textarea class="form-control" rows="4" placeholder="Mensaje"></textarea>
                        </div>
                        <button type="submit" class="btn btn-primary">Enviar</button>
                    </form>
                </div>
                <aside class="col-lg-5 mt-4 mt-lg-0">
                    <div class="card p-4 shadow-sm h-100">
                        <h5 class="text-success">Canales de contacto</h5>
                        <p>Estamos disponibles para atender tus consultas y recibir tus comentarios.</p>
                        <div class="d-grid gap-2">
                            <a href="mailto:jair18042007@gmail.com" class="btn btn-outline-primary">Correo</a>
                            <a href="https://www.facebook.com/share/14dKGgcFMSz/" target="_blank" class="btn btn-outline-info">Facebook</a>
                            <a href="https://www.instagram.com/" target="_blank" class="btn btn-outline-danger">Instagram</a>
                        </div>
                    </div>
                </aside>
            </div>
        </section>
    </main>

    <footer>
        <p><strong>Nombre:</strong> Cristopher Jair Robalino Montes</p>
        <p><strong>Asignatura:</strong> DESARROLLO DE APLICACIONES WEB</p>
        <p><strong>Año:</strong> 2026</p>
    </footer>

    <img src="https://eva.pregrado.uea.edu.ec/eva2626/web/pluginfile.php/1/theme_moove/logo/1780768848/logo_eva_pregrado_2626.png" alt="Logo EVA" class="bottom-left">

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        const form = document.getElementById('formRegistro');
        const tabla = document.getElementById('tablaRegistros');
        const btnBorrarTodo = document.getElementById('btnBorrarTodo');

        document.addEventListener('DOMContentLoaded', mostrarRegistros);

        form.addEventListener('submit', function(event) {
            event.preventDefault();

            const nuevoRegistro = {
                nombre: document.getElementById('inputNombre').value,
                categoria: document.getElementById('selectCategoria').value,
                descripcion: document.getElementById('txtDescripcion').value
            };

            let registros = JSON.parse(localStorage.getItem('bd_desarrolladores')) || [];
            registros.push(nuevoRegistro);
            localStorage.setItem('bd_desarrolladores', JSON.stringify(registros));

            mostrarRegistros();
            form.reset();
        });

        function mostrarRegistros() {
            tabla.innerHTML = '';
            let registros = JSON.parse(localStorage.getItem('bd_desarrolladores')) || [];

            if (registros.length === 0) {
                tabla.innerHTML = '<tr><td colspan="3" class="text-center text-muted">No hay registros guardados en la base de datos.</td></tr>';
                return;
            }

            registros.forEach(function(item) {
                const fila = document.createElement('tr');
                let badgeColor = 'bg-primary';
                if (item.categoria === 'Backend') badgeColor = 'bg-danger';
                if (item.categoria === 'Fullstack') badgeColor = 'bg-warning text-dark';

                fila.innerHTML = `
                    <td><strong>${item.nombre}</strong></td>
                    <td><span class="badge ${badgeColor}">${item.categoria}</span></td>
                    <td>${item.descripcion}</td>
                `;
                tabla.appendChild(fila);
            });
        }

        btnBorrarTodo.addEventListener('click', function() {
            if (confirm('¿Seguro que deseas vaciar todos los registros guardados?')) {
                localStorage.removeItem('bd_desarrolladores');
                mostrarRegistros();
            }
        });
    </script>
</body>
</html>
