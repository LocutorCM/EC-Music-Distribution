# EC Music Distribution

Portal web para artistas: registro e inicio de sesión, carga de audio WAV/MP3 y portada, ficha de lanzamiento, catálogo privado y revisión administrativa.

## Activar backend

GitHub Pages solo sirve la web. Para cuentas, base de datos y archivos se necesita un proyecto Supabase.

1. Crea un proyecto gratuito en https://supabase.com/.
2. Abre SQL Editor y ejecuta todo el archivo supabase/schema.sql.
3. En Project Settings / API copia Project URL y la clave pública anon o publishable.
4. Coloca esos valores en config.js. Nunca pongas la clave service_role ni secretos en archivos públicos.
5. En Authentication / URL Configuration agrega como Site URL y Redirect URL la dirección https://locutorcm.github.io/EC-Music-Distribution/.
6. Habilita Email en Authentication / Providers.
7. Crea tu cuenta en la página. Para darte rol administrador, ejecuta en SQL Editor: UPDATE public.profiles SET role='admin' WHERE id=(SELECT id FROM auth.users WHERE email='TU_CORREO');
8. Sube los cambios a main para publicar con GitHub Actions.

## Funciones incluidas

- Cuentas de artistas mediante Supabase Auth.
- Subida de audio y portada a almacenamiento con políticas por usuario.
- Metadatos de sencillo, EP o álbum.
- Catálogo y estados de revisión.
- Administración interna para aprobar o solicitar cambios.
- Diseño responsive.

## Distribución digital real: todavía requiere integración externa

Esta versión NO envía música a Spotify, Apple Music, YouTube Music, Deezer, Amazon Music ni TIDAL. No genera ISRC/UPC oficiales, no crea perfiles Topic/Art Tracks, no recibe reportes de regalías ni realiza pagos. El estado aprobado internamente no significa que se haya enviado o publicado.

Para distribuir realmente, EC Music Distribution necesita firmar contrato con un agregador/distribuidor mayorista que acepte sub-distribuidores, o conseguir acuerdos directos con plataformas. El socio debe proporcionar acceso/API y requisitos contractuales. La integración debe vivir en un backend seguro, nunca en el JavaScript público. También hacen falta contratos de licencia, autorización de titulares, políticas de privacidad, proceso de bajas/reclamaciones y contabilidad de regalías.

No se deben prometer publicaciones ni marcar canciones como entregadas hasta recibir confirmación real del socio distribuidor.
