# Rust

[Rust](https://www.rust-lang.org) is a language empowering everyone to build reliable and efficient software.

and most of kime code is written in Rust that makes kime more safe

## Engine

100% **Rust**

## Indicator

Made with **Rust** but most code belong to glib, gio because `libappindicator-gtk3` use gtk3 as its name

## GTK

Made with **C** it's Rust at first time but there is no gtk2 Rust binding and gtk4 is very experimental

furthermore cargo doesn't allow get multiple gtk versions in one workspace

and it just 99% of call C function with C type so using Rust doesn't have many advantages

## Qt

Made with **C++** there is no way to invoke complex private Qt macro and inherit C++ class in Rust...

## XIM

Made with **Rust** except for depend of xcb, cairo

however the most important part, XIM protocol use [xim-rs](https://github.com/Riey/xim-rs) which is 100% Rust

it can be 100% Rust when draw preedit window without cairo then use x11rb's Rust implementation

## Wayland

100% **Rust** it uses Rust implementation of wayland-client