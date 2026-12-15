GWTBootstrap5 is a wrapper for [Bootstrap](https://getbootstrap.com/) 5.3, which helps you develop responsive, mobile first HTML, CSS, and JS projects on the web using Java and Google Web Toolkit (GWT). 

### Add GWTBootstrap5 to your project
Add GWTBootstrap5 to your project as a Maven dependency from Maven Central.

```xml
<dependency>
  <groupId>io.github.gwtbootstrap5</groupId>
  <artifactId>gwtbootstrap5</artifactId>
  <version>0.5.0</version>
</dependency>
```

### Upgrading to 0.4.0
0.4.0 removes the APIs deprecated in 0.3.1, moves the extras to jQuery 4, and gives each date picker and select engine its own GWT module: apps that inherit the engine's `...Resources` or `...URL` module don't change. See [UPGRADING.md](UPGRADING.md) for the breaking changes of each version and how to update your code.

### Final Release
* 0.5.0 - Released on 2026-12-15.
  * Based on Bootstrap v5.3.9. Tests on JUnit 6 and GwtMockito.
* 0.4.0 - Released on 8 October 2026.
  * Based on Bootstrap v5.3.8. Choices.js and Slim Select as select engines, each date picker and select engine in its own module, jQuery 4 in the extras, the Bootstrap 5.3 options and classes that had no API.
* 0.3.1 - Released on 7 October 2026.
  * Based on Bootstrap v5.3.8. `StickyHelper` for the sticky positions (`Affix` deprecated), `Bootbox.init` fixed, bundled JavaScript libraries updated.
* 0.3.0 - Released on 7 October 2026.
  * Based on Bootstrap v5.3.8. Deprecated APIs removed, extras destroy their JavaScript widget on unload, Javadoc for the whole public API.
* 0.2.0 - Released on 5 October 2026.
  * Based on Bootstrap v5.3.8. JsInterop instead of JSNI, no jQuery in core, new `io.github.gwtbootstrap5` groupId.
* 0.1.12 - Released on 23 April 2026.
  * Based on Bootstrap v5.3.x

### Links
* [Demo](https://gwtbootstrap5.github.io/) - Every widget of GwtBootstrap5 and its extras running, next to the UiBinder code that creates it.
* [Getting started](https://gwtbootstrap5.github.io/#setup) - Dependencies, the GWT module to inherit and the host page.
* [Upgrading](UPGRADING.md) - The breaking changes of each version and how to update your code.
* [API Docs](https://javadoc.io/doc/io.github.gwtbootstrap5/gwtbootstrap5) - The GwtBootstrap5 Javadoc.
* [Extras API Docs](https://javadoc.io/doc/io.github.gwtbootstrap5/gwtbootstrap5-extras) - The GwtBootstrap5 Extras Javadoc.
* [Maven Central](https://central.sonatype.com/namespace/io.github.gwtbootstrap5) - The published artifacts.
* [Issues](https://github.com/gwtbootstrap5/gwtbootstrap5/issues) - Questions and bug reports for the core module.
* [Extras Issues](https://github.com/gwtbootstrap5/gwtbootstrap5-extras/issues) - Questions and bug reports for the extras.

### Building from source
The `gwtbootstrap5` and `gwtbootstrap5-extras` modules are git submodules, so clone recursively:
```
git clone --recursive https://github.com/gwtbootstrap5/gwtbootstrap5-parent.git
```
