pkgname=docbook5-xml
pkgver=5.0
pkgrel=1
pkgdesc="a complete rewrite of the well-known DocBook 4 XML schema (DTD, Relax NG, W3C schema) for Docbook 5.X"
arch=('x86_64')
url="https://docbook.org/schemas/5x"
license=('LicenseRef-docbook5-xml')
depends=('libxml2')
install=${pkgname}.install
source=(https://docbook.org/xml/${pkgver}/docbook-${pkgver}.zip)
sha256sums=(3dcd65e1f5d9c0c891b3be204fa2bb418ce485d32310e1ca052e81d36623208e)

package() {
    cd docbook-${pkgver}

    install -vdm755 ${pkgdir}/usr/share/xml/docbook/schema/{dtd,rng,sch,xsd}/${pkgver}
    install -vm644  dtd/* ${pkgdir}/usr/share/xml/docbook/schema/dtd/${pkgver}
    install -vm644  rng/* ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}
    install -vm644  sch/* ${pkgdir}/usr/share/xml/docbook/schema/sch/${pkgver}
    install -vm644  xsd/* ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}

    xmlcatalog --noout --create ${pkgdir}/usr/share/xml/docbook/schema/dtd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "public"             \
        "-//OASIS//DTD DocBook XML ${pkgver}//EN" \
        "docbook.dtd" ${pkgdir}/usr/share/xml/docbook/schema/dtd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "system"                                     \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/dtd/docbook.dtd" \
        "docbook.dtd" ${pkgdir}/usr/share/xml/docbook/schema/dtd/${pkgver}/catalog.xml

    xmlcatalog --noout --create ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                         \
        "http://docbook.org/xml/${pkgver}/rng/docbook.rng" \
        "docbook.rng" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                        \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/rng/docbook.rng" \
        "docbook.rng" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                           \
        "http://docbook.org/xml/${pkgver}/rng/docbookxi.rng" \
        "docbookxi.rng" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                          \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/rng/docbookxi.rng" \
        "docbookxi.rng" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                         \
        "http://docbook.org/xml/${pkgver}/rng/docbook.rnc" \
        "docbook.rnc" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                        \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/rng/docbook.rnc" \
        "docbook.rnc" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                           \
        "http://docbook.org/xml/${pkgver}/rng/docbookxi.rnc" \
        "docbookxi.rnc" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                          \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/rng/docbookxi.rnc" \
        "docbookxi.rnc" ${pkgdir}/usr/share/xml/docbook/schema/rng/${pkgver}/catalog.xml

    xmlcatalog --noout --create ${pkgdir}/usr/share/xml/docbook/schema/sch/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                         \
        "http://docbook.org/xml/${pkgver}/sch/docbook.sch" \
        "docbook.sch" ${pkgdir}/usr/share/xml/docbook/schema/sch/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                        \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/sch/docbook.sch" \
        "docbook.sch" ${pkgdir}/usr/share/xml/docbook/schema/sch/${pkgver}/catalog.xml

    xmlcatalog --noout --create ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                         \
        "http://docbook.org/xml/${pkgver}/xsd/docbook.xsd" \
        "docbook.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                        \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/xsd/docbook.xsd" \
        "docbook.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                           \
        "http://docbook.org/xml/${pkgver}/xsd/docbookxi.xsd" \
        "docbookxi.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                          \
        "http://www.oasis-open.org/docbook/xml/${pkgver}/xsd/docbookxi.xsd" \
        "docbookxi.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                       \
        "http://docbook.org/xml/${pkgver}/xsd/xlink.xsd" \
        "xlink.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                       \
         "http://www.oasis-open.org/docbook/xml/${pkgver}/xsd/xlink.xsd" \
         "xlink.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                      \
         "http://docbook.org/xml/${pkgver}/xsd/xml.xsd" \
         "xml.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml

    xmlcatalog --noout --add "uri"                                     \
         "http://www.oasis-open.org/docbook/xml/${pkgver}/xsd/xml.xsd" \
         "xml.xsd" ${pkgdir}/usr/share/xml/docbook/schema/xsd/${pkgver}/catalog.xml
}