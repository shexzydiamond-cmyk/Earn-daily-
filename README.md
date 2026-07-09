<!-- Main Entry Screen Container (Place before Home Screen) -->
<div class="max-w-md mx-auto bg-slate-900 p-8 rounded-2xl shadow-xl border border-slate-800 text-slate-100">
  
  <!-- Header / Branding -->
  <div class="text-center mb-8">
    <h2 class="text-3xl font-extrabold text-white tracking-tight mb-2">Welcome Back</h2>
    <p class="text-sm text-slate-400">Please sign in to access your dashboard</p>
  </div>
  
  <form action="#" method="POST" class="space-y-5">
    <!-- Email / Username Input -->
    <div>
      <label class="block text-xs font-semibold text-slate-400 uppercase tracking-wider mb-2">Email Address</label>
      <input type="email" name="email" class="w-full px-4 py-3 bg-slate-800 border border-slate-700 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-transparent text-white placeholder-slate-500 transition duration-150" placeholder="name@example.com" required>
    </div>

    <!-- Password Input -->
    <div>
      <div class="flex justify-between items-center mb-2">
        <label class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Password</label>
        <a href="#" class="text-xs font-semibold text-emerald-400 hover:text-emerald-300 transition">Forgot password?</a>
      </div>
      <input type="password" name="password" class="w-full px-4 py-3 bg-slate-800 border border-slate-700 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-transparent text-white placeholder-slate-500 transition duration-150" placeholder="••••••••" required>
    </div>

    <!-- Remember Me & Redirect Links immediately below inputs -->
    <div class="flex items-center justify-between pt-1">
      <div class="flex items-center">
        <input id="remember-me" name="remember-me" type="checkbox" class="h-4 w-4 rounded bg-slate-800 border-slate-700 text-emerald-500 focus:ring-emerald-500 focus:ring-offset-slate-900">
        <label for="remember-me" class="ml-2 block text-sm text-slate-400 select-none">Remember me</label>
      </div>
    </div>

    <!-- Main Submit Login Button -->
    <button type="submit" class="w-full mt-2 bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-bold py-3 px-4 rounded-xl shadow-lg shadow-emerald-500/20 transition duration-200 uppercase tracking-wider text-sm">
      Log In
    </button>
  </form>

  <!-- Create Account Context Placement (Under Main Login Form) -->
  <p class="mt-5 text-center text-sm text-slate-400">
    Don't have an account yet? 
    <a href="#" class="font-semibold text-emerald-400 hover:text-emerald-300 transition underline decoration-2 underline-offset-4">Create account</a>
  </p>

  <!-- Visual Divider -->
  <div class="relative my-6 flex items-center justify-center">
    <div class="absolute inset-0 flex items-center">
      <div class="w-full border-t border-slate-800"></div>
    </div>
    <span class="relative bg-slate-900 px-3 text-xs uppercase tracking-widest text-slate-500 font-medium">Or continue with</span>
  </div>

  <!-- Google Authentication Button -->
  <button type="button" class="w-full bg-slate-800 hover:bg-slate-750 text-white font-medium py-3 px-4 rounded-xl border border-slate-700 transition duration-150 flex items-center justify-center gap-3 text-sm shadow-sm">
    <!-- Simplified SVG Google Logo Graphic -->
    <svg class="h-5 w-5" viewBox="0 0 24 24" width="24" height="24" xmlns="http://www.w3.org/2000/svg">
      <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/>
      <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/>
      <path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.06H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.94l2.85-2.22.81-.63z" fill="#FBBC05"/>
      <path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.06l3.66 2.84c.87-2.6 3.3-4.52 6.16-4.52z" fill="#EA4335"/>
    </svg>
    <span>Sign in with Google</span>
  </button>
</div>
