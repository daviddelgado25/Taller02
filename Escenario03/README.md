## En primer lugar
Realice un css para el html que nos dio en la tarea
## Reto 1
xquery version "3.1";

declare namespace file = "http://expath.org/ns/file";
declare namespace validate = "http://basex.org/modules/validate";

let $xml := doc("retro_vault.xml")
let $xsd := doc("retro_vault.xsd")

return
  if (not(validate:xsd($xml, $xsd))) then
    error(xs:QName("error"), "XML no válido según el XSD.")
  else
    let $items := $xml/RetroGamingVault/Item[@categoria="Hardware" and AnioLanzamiento < 1985]
    let $html :=
      <html>
        <head>
          <meta charset="UTF-8"/>
          <title>Hardware antes de 1985</title>
        </head>
        <body>
          <h1>Hardware antes de 1985</h1>
          {
            for $i in $items
            return
              <p>
                { $i/Nombre/text() } -
                { $i/Fabricante/text() } -
                { $i/AnioLanzamiento/text() }
              </p>
          }
        </body>
      </html>
    return file:write(
      "C:/RUTA/hardware_era_dorada.html",
      $html,
      map {
        "method": "html",
        "omit-xml-declaration": "yes",
        "encoding": "UTF-8"
      }
    )
## Reto 2
xquery version "3.1";

declare namespace file = "http://expath.org/ns/file";
declare namespace validate = "http://basex.org/modules/validate";

let $xml := doc("retro_vault.xml")
let $xsd := doc("retro_vault.xsd")

return
  if (not(validate:xsd($xml, $xsd))) then
    error(xs:QName("error"), "XML no válido según el XSD.")
  else
    let $items := $xml/RetroGamingVault/Item[EstadoConservacion = 5]
    let $html :=
      <html>
        <head>
          <meta charset="UTF-8"/>
          <title>Estado Menta (5)</title>
        </head>
        <body>
          <h1>Objetos en estado de conservación 5</h1>
          {
            for $i in $items
            return
              <p>
                { $i/Nombre/text() } -
                { $i/Fabricante/text() } -
                { $i/AnioLanzamiento/text() }
              </p>
          }
        </body>
      </html>
    return file:write(
      "C:/RUTA/estado_menta.html",
      $html,
      map {
        "method": "html",
        "omit-xml-declaration": "yes",
        "encoding": "UTF-8"
      }
    )
## Reto 3
xquery version "3.1";

declare namespace file = "http://expath.org/ns/file";
declare namespace validate = "http://basex.org/modules/validate";

declare variable $serial as xs:string external;

let $xml := doc("retro_vault.xml")
let $xsd := doc("retro_vault.xsd")

return
  if (not(validate:xsd($xml, $xsd))) then
    error(xs:QName("error"), "XML no válido según el XSD.")
  else
    let $item := $xml/RetroGamingVault/Item[SerialNumber = $serial]
    return
      if (empty($item)) then
        error(xs:QName("noItem"), concat("No existe el serial: ", $serial))
      else
        let $html :=
          <html>
            <head>
              <meta charset="UTF-8"/>
              <title>Certificado { $serial }</title>
            </head>
            <body>
              <h1>Certificado de Autenticidad</h1>
              <p><strong>Nombre:</strong> { $item/Nombre/text() }</p>
              <p><strong>Fabricante:</strong> { $item/Fabricante/text() }</p>
              <p><strong>Año:</strong> { $item/AnioLanzamiento/text() }</p>
              <p><strong>Serial:</strong> { $item/SerialNumber/text() }</p>
              <p><strong>Estado:</strong> { $item/EstadoConservacion/text() }</p>
              <p><strong>Valor:</strong> { $item/ValorEstimado/text() } { $item/ValorEstimado/@moneda }</p>
            </body>
          </html>
        let $file := concat("C:/RUTA/certificado_", replace($serial, "#", "_"), ".html")
        return file:write(
          $file,
          $html,
          map {
            "method": "html",
            "omit-xml-declaration": "yes",
            "encoding": "UTF-8"
          }
        )