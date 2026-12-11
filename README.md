<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Resume Builder</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @media print {
      body * { visibility: hidden; }
      #resume-preview, #resume-preview * { visibility: visible; }
      #resume-preview {
        position: absolute;
        left: 0;
        top: 0;
        width: 100%;
        box-shadow: none !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 font-sans antialiased">

  <!-- Top Bar -->
  <header class="bg-slate-900 text-white px-6 py-4 flex flex-wrap items-center justify-between gap-4 no-print">
    <div>
      <h1 class="text-xl font-bold tracking-tight">AI Resume Builder</h1>
      <p class="text-xs text-slate-400">Client-side • Ready for GitHub Pages</p>
    </div>
    <div class="flex items-center gap-3">
      <input 
        type="password" 
        id="api-key" 
        placeholder="Paste Gemini API Key..." 
        class="bg-slate-800 border border-slate-700 text-sm rounded-lg px-3 py-2 text-white placeholder-slate-400 focus:outline-none focus:border-blue-500 w-64"
      />
      <button 
        onclick="window.print()" 
        class="bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition cursor-pointer"
      >
        Download PDF
      </button>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="max-w-7xl mx-auto p-6 grid grid-cols-1 lg:grid-cols-2 gap-8">
    
    <!-- Left Column: Editor -->
    <section class="bg-white p-6 rounded-xl shadow-sm border border-slate-200 space-y-6 no-print">
      <div class="border-b pb-3">
        <h2 class="text-lg font-semibold text-slate-800">1. Your Details & Target Role</h2>
        <p class="text-xs text-slate-500">Fill in rough notes—let AI polish the phrasing and keywords.</p>
      </div>

      <!-- Target Job Description for Tailoring -->
      <div class="bg-blue-50/70 p-4 rounded-lg border border-blue-100 space-y-2">
        <label class="block text-xs font-semibold uppercase tracking-wider text-blue-800">Target Job Title / Description (Optional)</label>
        <textarea id="target-jd" rows="2" placeholder="Paste target job title or key requirements to tailor your resume..." class="w-full text-sm p-2.5 border border-blue-200 rounded-lg bg-white focus:outline-none focus:border-blue-500"></textarea>
      </div>

      <!-- Personal Info -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1">Full Name</label>
          <input type="text" id="name" oninput="updatePreview()" placeholder="Alex Morgan" class="w-full text-sm p-2.5 border rounded-lg" />
        </div>
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1">Professional Title</label>
          <input type="text" id="role" oninput="updatePreview()" placeholder="Senior Product Manager" class="w-full text-sm p-2.5 border rounded-lg" />
        </div>
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1">Email</label>
          <input type="email" id="email" oninput="updatePreview()" placeholder="alex@example.com" class="w-full text-sm p-2.5 border rounded-lg" />
        </div>
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1">Phone & Location</label>
          <input type="text" id="contact" oninput="updatePreview()" placeholder="+1 555-0192 • Bengaluru, IN" class="w-full text-sm p-2.5 border rounded-lg" />
        </div>
        <div class="sm:col-span-2">
          <label class="block text-xs font-medium text-slate-600 mb-1">LinkedIn / Portfolio URL</label>
          <input type="text" id="links" oninput="updatePreview()" placeholder="linkedin.com/in/alexmorgan • github.com/alexm" class="w-full text-sm p-2.5 border rounded-lg" />
        </div>
      </div>

      <!-- Summary -->
      <div>
        <div class="flex justify-between items-center mb-1">
          <label class="block text-xs font-medium text-slate-600">Professional Summary</label>
          <button onclick="enhanceField('summary')" id="btn-summary" class="text-xs bg-indigo-50 text-indigo-700 hover:bg-indigo-100 font-medium px-2.5 py-1 rounded-md transition cursor-pointer">
            ✨ AI Rewrite
          </button>
        </div>
        <textarea id="summary" oninput="updatePreview()" rows="3" placeholder="Write a few rough sentences about your background..." class="w-full text-sm p-2.5 border rounded-lg"></textarea>
      </div>

      <!-- Experience -->
      <div>
        <div class="flex justify-between items-center mb-1">
          <label class="block text-xs font-medium text-slate-600">Work Experience (Role, Company, Dates & Bullet Points)</label>
          <button onclick="enhanceField('experience')" id="btn-experience" class="text-xs bg-indigo-50 text-indigo-700 hover:bg-indigo-100 font-medium px-2.5 py-1 rounded-md transition cursor-pointer">
            ✨ AI Optimize Bullets
          </button>
        </div>
        <textarea id="experience" oninput="updatePreview()" rows="6" placeholder="Sales Lead | Acme Corp | 2024 - Present&#10;- Handled inbound leads and closed deals&#10;- Managed CRM pipeline" class="w-full text-sm p-2.5 border rounded-lg font-mono"></textarea>
      </div>

      <!-- Education -->
      <div>
        <label class="block text-xs font-medium text-slate-600 mb-1">Education</label>
        <textarea id="education" oninput="updatePreview()" rows="2" placeholder="B.B.A. in Business Administration — Presidency College (2023)" class="w-full text-sm p-2.5 border rounded-lg"></textarea>
      </div>

      <!-- Skills -->
      <div>
        <div class="flex justify-between items-center mb-1">
          <label class="block text-xs font-medium text-slate-600">Skills</label>
          <button onclick="enhanceField('skills')" id="btn-skills" class="text-xs bg-indigo-50 text-indigo-700 hover:bg-indigo-100 font-medium px-2.5 py-1 rounded-md transition cursor-pointer">
            ✨ Suggest ATS Keywords
          </button>
        </div>
        <textarea id="skills" oninput="updatePreview()" rows="2" placeholder="CRM Management, Lead Generation, Google Workspace, Data Analysis" class="w-full text-sm p-2.5 border rounded-lg"></textarea>
      </div>
    </section>

    <!-- Right Column: Live ATS Resume Preview -->
    <section class="flex flex-col">
      <div class="mb-3 flex justify-between items-center no-print">
        <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Live ATS-Friendly Preview</span>
        <span class="text-xs text-slate-400">Updates automatically</span>
      </div>

      <div id="resume-preview" class="bg-white p-10 rounded-xl shadow-md border border-slate-200 min-h-[842px] text-slate-900">
        <!-- Header -->
        <div class="border-b-2 border-slate-800 pb-4 mb-5">
          <h1 id="prev-name" class="text-3xl font-bold tracking-tight uppercase text-slate-900">YOUR NAME</h1>
          <p id="prev-role" class="text-base font-medium text-slate-600 mt-0.5">Target Professional Title</p>
          <div class="flex flex-wrap gap-x-4 gap-y-1 text-xs text-slate-600 mt-2">
            <span id="prev-email">email@example.com</span>
            <span>•</span>
            <span id="prev-contact">+91 00000 00000 • City, Country</span>
            <span>•</span>
            <span id="prev-links">linkedin.com/in/username</span>
          </div>
        </div>

        <!-- Summary -->
        <div class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-widest text-slate-800 border-b border-slate-300 pb-1 mb-2">Professional Summary</h3>
          <p id="prev-summary" class="text-sm leading-relaxed text-slate-700 whitespace-pre-line">Your professional summary will appear here. Use the AI Rewrite button to turn rough notes into a strong executive pitch.</p>
        </div>

        <!-- Experience -->
        <div class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-widest text-slate-800 border-b border-slate-300 pb-1 mb-2">Experience</h3>
          <div id="prev-experience" class="text-sm leading-relaxed text-slate-700 whitespace-pre-line">Job Title | Company Name | Dates
• Add your achievements and responsibilities on the left.
• Click "AI Optimize Bullets" to add action verbs and measurable impact.</div>
        </div>

        <!-- Education -->
        <div class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-widest text-slate-800 border-b border-slate-300 pb-1 mb-2">Education</h3>
          <p id="prev-education" class="text-sm leading-relaxed text-slate-700 whitespace-pre-line">Degree — University / College Name (Year)</p>
        </div>

        <!-- Skills -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-widest text-slate-800 border-b border-slate-300 pb-1 mb-2">Core Skills</h3>
          <p id="prev-skills" class="text-sm leading-relaxed text-slate-700 whitespace-pre-line">Skill 1, Skill 2, Skill 3, Skill 4</p>
        </div>
      </div>
    </section>

  </main>

  <script>
    // Sync form inputs to live preview
    function updatePreview() {
      const fields = ['name', 'role', 'email', 'contact', 'links', 'summary', 'experience', 'education', 'skills'];
      fields.forEach(id => {
        const val = document.getElementById(id).value.trim();
        const prevEl = document.getElementById('prev-' + id);
        if (val) prevEl.textContent = val;
      });
    }

    
