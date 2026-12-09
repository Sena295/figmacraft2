# Instalar o FigmaCraft em outro computador

FigmaCraft é uma cópia do projeto open source **FigCraft** (veja [UPSTREAM.md](UPSTREAM.md)), um editor de design escrito em Rust. Este repositório é um retrato do código, sem o histórico original.

## O que você precisa antes

- Git
- Rust 1.95 ou superior, instalado pelo [rustup](https://rustup.rs) (o projeto usa a edição 2024)
- No Windows: as "Build Tools" do Visual Studio com o componente C++ (o rustup avisa se faltar)
- No Linux: as bibliotecas de janela e áudio do seu sistema (o `cargo` mostra o que faltar)

## Passo a passo

1. Baixe o código:
   ```powershell
   git clone https://github.com/Sena295/figmacraft.git
   cd figmacraft
   ```
2. Opcional, para as fontes oficiais da interface (sem isso ele usa as fontes do sistema):
   ```powershell
   git clone https://github.com/storytold/craft-fonts ..\craft-fonts
   ```
3. Abra o app (a primeira compilação demora vários minutos):
   ```powershell
   cargo run --release -p figcraft
   ```

## Outras partes

```powershell
cargo run --release -p figcraft-server   # servidor de colaboração (docs/server.md)
cargo test --workspace                   # testes
cargo xtask wasm                         # versão web (precisa do trunk: cargo install trunk)
```

Se você clonou as fontes depois da primeira compilação, rode `cargo clean -p figcraft-text` uma vez.

## O que não está aqui

Nada de segredo: o projeto não usa `.env`. A pasta `plan/` do autor original é local e não existe neste repositório.
