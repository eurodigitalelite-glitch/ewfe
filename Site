"use client";

import { Check, Shield, Download, RefreshCw, BookOpen, Star } from "lucide-react";

export default function Home() {
  return (
    <div className="min-h-screen bg-[#F7F7F9]">
      {/* HERO SECTION */}
      <section className="bg-[#F7F7F9] py-12 md:py-20 px-4">
        <div className="max-w-7xl mx-auto">
          <div className="grid md:grid-cols-2 gap-8 md:gap-12 items-center">
            {/* Texto Hero */}
            <div className="order-2 md:order-1 text-center md:text-left">
              <h1 className="text-4xl md:text-5xl lg:text-6xl font-bold text-[#1A2E44] mb-6 leading-tight">
                3 E-Books Prontos Para Revenda — 17€
              </h1>
              <p className="text-lg md:text-xl text-[#2A2A2C] mb-8 leading-relaxed">
                Cada e-book vale 17€ no mercado.<br />
                Você recebe os 3 + criativos + segmentação + estratégias.
              </p>
              
              {/* CTA Principal */}
              <button className="bg-[#F28A2E] hover:bg-[#d97a26] text-white font-semibold text-lg px-10 py-4 rounded-lg transition-all duration-300 hover:scale-105 shadow-lg mb-8 w-full md:w-auto">
                Comprar Agora – 17€
              </button>

              {/* Selos de Confiança */}
              <div className="flex flex-wrap justify-center md:justify-start gap-4 md:gap-6 text-sm text-[#4A6FA5]">
                <div className="flex items-center gap-2">
                  <Shield className="w-5 h-5" />
                  <span>PayPal Secure</span>
                </div>
                <div className="flex items-center gap-2">
                  <Download className="w-5 h-5" />
                  <span>Download imediato</span>
                </div>
                <div className="flex items-center gap-2">
                  <RefreshCw className="w-5 h-5" />
                  <span>Licença para revenda</span>
                </div>
              </div>
            </div>

            {/* Imagem Mockup */}
            <div className="order-1 md:order-2">
              <div className="bg-gradient-to-br from-[#4A6FA5] to-[#1A2E44] rounded-2xl p-8 shadow-2xl">
                <div className="bg-white rounded-lg p-6 text-center">
                  <div className="text-[#1A2E44] font-bold text-xl mb-4">3 E-Books Premium</div>
                  <div className="space-y-2 text-[#2A2A2C]">
                    <div className="h-32 bg-gradient-to-r from-[#4A6FA5] to-[#1A2E44] rounded-lg flex items-center justify-center text-white font-semibold">
                      E-Book #1
                    </div>
                    <div className="h-32 bg-gradient-to-r from-[#1A2E44] to-[#4A6FA5] rounded-lg flex items-center justify-center text-white font-semibold">
                      E-Book #2
                    </div>
                    <div className="h-32 bg-gradient-to-r from-[#4A6FA5] to-[#1A2E44] rounded-lg flex items-center justify-center text-white font-semibold">
                      E-Book #3
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* SEÇÃO 1 - O que você recebe */}
      <section className="bg-[#F7F7F9] py-16 md:py-24 px-4">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl md:text-4xl font-bold text-[#1A2E44] text-center mb-12">
            O que você recebe por 17€
          </h2>
          
          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            {[
              "3 e-books digitais com licença de revenda",
              "Cada e-book vale 17€ individualmente",
              "Arquivos profissionais em PDF",
              "Criativos estáticos prontos para anunciar",
              "Segmentações testadas por país",
              "Estratégia de tráfego pago",
              "Estratégia de vendas no orgânico",
              "Países validados para vender (Romênia, Polônia, Hungria, Portugal)",
              "Passo a passo para anunciar em 24h"
            ].map((item, index) => (
              <div key={index} className="flex items-start gap-3 bg-white p-5 rounded-lg shadow-sm hover:shadow-md transition-shadow">
                <Check className="w-6 h-6 text-[#F28A2E] flex-shrink-0 mt-1" />
                <span className="text-[#2A2A2C]">{item}</span>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* SEÇÃO 2 - Por que esse é o melhor momento */}
      <section className="bg-[#1A2E44] py-16 md:py-24 px-4">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-3xl md:text-4xl font-bold text-white mb-6">
            Final do ano é o pico de vendas digitais
          </h2>
          <p className="text-lg md:text-xl text-white/90 leading-relaxed">
            Período de maior procura, compras por impulso, e consumo de produtos digitais.
            Você entra com produtos validados e estrutura pronta.
          </p>
        </div>
      </section>

      {/* SEÇÃO 3 - E-books individuais - LAYOUT RENOVADO */}
      <section className="bg-white py-16 md:py-24 px-4">
        <div className="max-w-7xl mx-auto">
          <h2 className="text-3xl md:text-4xl font-bold text-[#1A2E44] text-center mb-4">
            Os 3 E-Books Incluídos
          </h2>
          <p className="text-center text-[#2A2A2C] mb-12 text-lg">
            Produtos digitais validados e prontos para revenda imediata
          </p>
          
          <div className="grid lg:grid-cols-3 gap-8 mb-16">
            {[
              {
                title: "E-Book Premium #1",
                description: "Conteúdo profissional validado no mercado europeu com alta taxa de conversão e estratégias comprovadas",
                features: ["PDF Profissional", "Design Premium", "Conteúdo Validado"]
              },
              {
                title: "E-Book Premium #2",
                description: "Material completo e estruturado para venda imediata em múltiplos países com público segmentado",
                features: ["Pronto para Vender", "Multi-idioma", "Alta Conversão"]
              },
              {
                title: "E-Book Premium #3",
                description: "Produto digital de alto valor com estratégias de venda já testadas e otimizadas para resultados",
                features: ["Estratégias Testadas", "Mercado Validado", "ROI Comprovado"]
              }
            ].map((ebook, index) => (
              <div key={index} className="group bg-[#F7F7F9] rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-300 hover:-translate-y-2">
                {/* Mockup do E-book */}
                <div className="relative bg-gradient-to-br from-[#4A6FA5] to-[#1A2E44] h-64 flex items-center justify-center overflow-hidden">
                  <div className="absolute inset-0 bg-black/10 group-hover:bg-black/0 transition-all"></div>
                  <BookOpen className="w-24 h-24 text-white/90 group-hover:scale-110 transition-transform" />
                  <div className="absolute top-4 right-4 bg-[#F28A2E] text-white px-3 py-1 rounded-full text-sm font-bold">
                    17€
                  </div>
                </div>

                {/* Conteúdo do Card */}
                <div className="p-6">
                  <h3 className="text-2xl font-bold text-[#1A2E44] mb-3">{ebook.title}</h3>
                  <p className="text-[#2A2A2C] mb-6 leading-relaxed">{ebook.description}</p>
                  
                  {/* Features */}
                  <div className="space-y-2 mb-6">
                    {ebook.features.map((feature, idx) => (
                      <div key={idx} className="flex items-center gap-2 text-sm text-[#4A6FA5]">
                        <Star className="w-4 h-4 fill-[#F28A2E] text-[#F28A2E]" />
                        <span>{feature}</span>
                      </div>
                    ))}
                  </div>

                  {/* Preço Individual */}
                  <div className="border-t border-[#4A6FA5]/20 pt-4">
                    <div className="flex items-center justify-between">
                      <span className="text-[#2A2A2C]">Valor individual:</span>
                      <span className="text-3xl font-bold text-[#F28A2E]">17€</span>
                    </div>
                  </div>
                </div>
              </div>
            ))}
          </div>

          {/* Cálculo de Valor - REDESENHADO */}
          <div className="bg-gradient-to-br from-[#1A2E44] to-[#4A6FA5] rounded-2xl p-8 md:p-12 text-center max-w-2xl mx-auto shadow-2xl">
            <div className="bg-white/10 backdrop-blur-sm rounded-xl p-8">
              <p className="text-white/90 text-xl mb-3">Valor total dos 3 e-books:</p>
              <p className="text-white text-5xl md:text-6xl font-bold line-through mb-6 opacity-70">51€</p>
              
              <div className="h-px bg-white/30 my-6"></div>
              
              <p className="text-white/90 text-xl mb-3">Você paga hoje apenas:</p>
              <p className="text-[#F28A2E] text-6xl md:text-7xl font-bold mb-4">17€</p>
              
              <div className="inline-block bg-[#F28A2E] text-white px-6 py-2 rounded-full text-lg font-semibold">
                Economia de 34€
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* SEÇÃO 4 - Estrutura para vender */}
      <section className="bg-[#F7F7F9] py-16 md:py-24 px-4">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl md:text-4xl font-bold text-[#1A2E44] text-center mb-12">
            Como você vai vender — tudo já vem pronto
          </h2>
          
          <div className="grid md:grid-cols-2 gap-6">
            {[
              "Criativos otimizados",
              "Segmentação por país (Romênia, Polônia, Hungria, Portugal)",
              "Estratégia orgânica para vender sem gastar",
              "Estratégia paga para acelerar",
              "Tutorial rápido: como rodar anúncio em 24h",
              "Países selecionados para volume e baixo custo",
              "Conteúdos que já vendem no mercado europeu"
            ].map((item, index) => (
              <div key={index} className="flex items-start gap-3 bg-white p-6 rounded-lg shadow-sm">
                <Check className="w-6 h-6 text-[#F28A2E] flex-shrink-0 mt-1" />
                <span className="text-[#2A2A2C] text-lg">{item}</span>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* SEÇÃO 5 - Faturamento possível */}
      <section className="bg-[#4A6FA5] py-16 md:py-24 px-4">
        <div className="max-w-4xl mx-auto">
          <h2 className="text-3xl md:text-4xl font-bold text-white text-center mb-8">
            Faturamento possível (lógica, não promessa)
          </h2>
          
          <div className="bg-white/10 backdrop-blur-sm rounded-xl p-8 text-white">
            <p className="text-xl mb-6 text-center">Cada venda: 17€</p>
            
            <div className="grid md:grid-cols-2 gap-4 text-lg">
              <div className="bg-white/10 rounded-lg p-4">2 vendas → <span className="font-bold">34€</span> (recupera o valor)</div>
              <div className="bg-white/10 rounded-lg p-4">5 vendas → <span className="font-bold">85€</span></div>
              <div className="bg-white/10 rounded-lg p-4">10 vendas → <span className="font-bold">170€</span></div>
              <div className="bg-white/10 rounded-lg p-4">20 vendas → <span className="font-bold">340€</span></div>
              <div className="bg-white/10 rounded-lg p-4">30 vendas → <span className="font-bold">510€</span></div>
            </div>
            
            <p className="text-center mt-6 text-xl font-semibold">
              O potencial existe — você revende quantas vezes quiser.
            </p>
          </div>
        </div>
      </section>

      {/* SEÇÃO 6 - Prova indireta */}
      <section className="bg-[#F7F7F9] py-16 px-4">
        <div className="max-w-4xl mx-auto">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            {[
              { icon: Shield, text: "PayPal Secure" },
              { icon: Download, text: "Download imediato" },
              { icon: Check, text: "Produtos usados mundialmente" },
              { icon: RefreshCw, text: "Conteúdo profissional" }
            ].map((item, index) => (
              <div key={index} className="bg-white p-6 rounded-lg shadow-sm">
                <item.icon className="w-10 h-10 text-[#4A6FA5] mx-auto mb-3" />
                <p className="text-[#2A2A2C] text-sm font-medium">{item.text}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* SEÇÃO FINAL - CTA */}
      <section className="bg-white py-16 md:py-24 px-4">
        <div className="max-w-3xl mx-auto text-center">
          <h2 className="text-3xl md:text-4xl font-bold text-[#1A2E44] mb-6">
            3 e-books de 17€ cada + estrutura completa — por 17€
          </h2>
          
          <p className="text-lg text-[#2A2A2C] mb-8">
            Pagamento seguro via PayPal.<br />
            Download imediato.<br />
            Revenda ilimitada.
          </p>
          
          <button className="bg-[#F28A2E] hover:bg-[#d97a26] text-white font-bold text-xl px-12 py-5 rounded-lg transition-all duration-300 hover:scale-105 shadow-2xl w-full md:w-auto">
            Comprar Agora – 17€
          </button>
        </div>
      </section>

      {/* Footer Minimalista */}
      <footer className="bg-[#1A2E44] py-8 px-4">
        <div className="max-w-6xl mx-auto text-center text-white/70 text-sm">
          <p>© 2024 - Todos os direitos reservados</p>
        </div>
      </footer>
    </div>
  );
}
