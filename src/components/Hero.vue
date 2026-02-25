<script>
export default {
  name: "Hero"
}
</script>

<template>
  <section id="hero"
    class="relative h-[80vh] flex flex-col justify-center items-center text-white text-center overflow-hidden">
    <!-- Animated Background Image -->
    <div class="absolute inset-0 bg-cover bg-center animate-background-scale"
      style="background-image: url('https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?q=80&w=1470&auto=format&fit=crop');">
    </div>

    <!-- Dark Overlay -->
    <div class="absolute inset-0 bg-black/60"></div>

    <!-- Content -->
    <div class="relative z-10 px-6">
      <h2 class="text-4xl md:text-6xl font-bold mb-4 mt-20 text-orange-400/80">
        Wear Your Style
      </h2>

      <p class="mb-6 text-sm text-white/90 max-w-xl mx-auto">
        Premium quality t-shirts designed for comfort and confidence.
      </p>

      <button class="px-8 py-3 rounded-xl 
                 bg-white/10 backdrop-blur-lg 
                 border border-white/30 
                 shadow-lg shadow-black/30
                 hover:bg-white/20 hover:-translate-y-1
                 active:scale-95
                 transition-all duration-300">
        <a href="#contact"> Contact Me!</a>
      </button>
    </div>
  </section>
  <!-- About Section -->
  <section id="about" class="py-20 bg-gray-50">
    <div class="container mx-auto px-6 lg:px-20">

      <div class="grid md:grid-cols-2 gap-12 items-center">

        <!-- Animated Image -->
        <div>
          <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab" alt="About our brand" class="rounded-2xl shadow-xl
                 animate-[float_4s_ease-in-out_infinite]" />
        </div>

        <!-- Text Content -->
        <div>
          <h2 class="text-4xl font-bold mb-6 text-black">
            About Our Brand
          </h2>

          <p class="text-black mb-4 leading-relaxed">
            We believe fashion should be simple, premium, and comfortable.
            Our t-shirts are crafted with high-quality materials to give you
            confidence and effortless style every day.
          </p>

          <p class="text-black mb-6 leading-relaxed">
            Designed for creators, thinkers, and trendsetters — our mission
            is to blend minimalism with bold identity.
          </p>

          <button class="px-6 py-3 rounded-xl 
               bg-orange-500 text-white 
               hover:bg-gray-800 
               transition duration-300">
            Learn More
          </button>
        </div>

      </div>

    </div>
  </section>
  <!-- Contact Section -->
  <section id="contact" class="py-20 bg-black/98 text-white">
    <div class="container mx-auto px-6 lg:px-20">

      <!-- Section Title -->
      <div class="text-center mb-12">
        <h2 class="text-4xl font-bold mb-4">Get In Touch</h2>
        <p class="text-white max-w-xl mx-auto">
          Have questions about our products or your order?
          We'd love to hear from you.
        </p>
      </div>

      <div class="grid md:grid-cols-2 gap-12">

        <!-- Contact Form -->
        <form class="space-y-6">
          <div>
            <label class="block mb-2 text-sm text-white">Name</label>
            <input type="text" placeholder="Your Name" class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 
                   focus:outline-none focus:ring-2 focus:ring-white/40" />
          </div>

          <div>
            <label class="block mb-2 text-sm text-white">Email</label>
            <input type="email" placeholder="your@email.com" class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 
                   focus:outline-none focus:ring-2 focus:ring-white/40" />
          </div>

          <div>
            <label class="block mb-2 text-sm text-white">Message</label>
            <textarea rows="4" placeholder="Your message..." class="w-full px-4 py-3 rounded-xl bg-gray-800 border border-gray-700 
                   focus:outline-none focus:ring-2 focus:ring-white/40"></textarea>
          </div>

          <button type="submit" class="w-full py-3 rounded-xl 
                 bg-orange-500 text-white font-semibold
                 hover:bg-orange-400 cursor-pointer 
                 transition duration-300">
            Send Message
          </button>
        </form>

        <!-- Contact Info -->
        <div class="flex flex-col justify-center space-y-6">
          <div>
            <h3 class="text-xl font-semibold mb-2">Our Store</h3>
            <p class="text-gray-400">
              123 Fashion Street <br />
              New York, NY 10001
            </p>
          </div>

          <div>
            <h3 class="text-xl font-semibold mb-2">Email</h3>
            <p class="text-gray-400">support@yourbrand.com</p>
          </div>

          <div>
            <h3 class="text-xl font-semibold mb-2">Phone</h3>
            <p class="text-gray-400">+1 (234) 567-890</p>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>
<style>
/* @keyframes float {

  0%,
  100% {
    transform: translateY(0px);
  }

  50% {
    transform: translateY(-15px);
  }
} */

html {
  scroll-behavior: smooth;
}

@keyframes background-scale {
  0% {
    transform: scale(1) translateY(0px);
  }

  50% {
    transform: scale(1.05) translateY(-10px);
  }

  100% {
    transform: scale(1) translateY(0px);
  }
}

.animate-background-scale {
  animation: background-scale 20s ease-in-out infinite;
}
</style>
