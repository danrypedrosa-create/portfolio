<template>
  <div class="section">
    <section class="relative overflow-hidden rounded-[2rem] border border-slate-800 bg-slate-950 px-6 py-12 sm:px-12 lg:py-20">
      <div aria-hidden="true" class="pointer-events-none absolute -right-24 -top-24 h-96 w-96 rounded-full bg-emerald-500/10 blur-3xl"></div>
      <div class="relative grid items-center gap-12 lg:grid-cols-[1.5fr_1fr]">
        <div class="space-y-6">
          <p class="flex items-center gap-2 text-sm font-medium tracking-wide text-emerald-300"><span class="h-2 w-2 rounded-full bg-emerald-400"></span> Open to remote cybersecurity opportunities</p>
          <p class="label">Danry Y. Pedrosa · BS Information Technology</p>
          <h1 class="text-4xl font-bold leading-tight tracking-tight text-white sm:text-6xl">L1 SOC Analyst<span class="block text-emerald-300">Cybersecurity Professional</span></h1>
          <p class="max-w-2xl text-lg leading-relaxed text-slate-300">I bring hands-on Tier 1 security operations experience in SIEM and XDR alert triage, endpoint security, threat intelligence, web application firewall monitoring and incident documentation. My focus is practical, evidence-driven cyber defense.</p>
          <div class="flex flex-wrap gap-3">
            <RouterLink to="/experience" class="btn-primary">Explore my experience</RouterLink>
            <RouterLink to="/certifications" class="btn-secondary">View credentials</RouterLink>
            <RouterLink to="/contact" class="btn-secondary">Contact me</RouterLink>
          </div>
          <p class="text-sm text-slate-400">Philippines · Open to remote SOC, junior security and technical support roles</p>
        </div>
        <aside class="space-y-5 rounded-3xl border border-slate-700/70 bg-slate-900/80 p-6 sm:p-8" aria-label="Professional highlights">
          <div class="flex items-center gap-4">
            <img src="/graduate.jpg" alt="Danry Y. Pedrosa" class="h-20 w-20 rounded-2xl object-cover ring-1 ring-slate-600" />
            <div><p class="font-semibold text-white">Danry Y. Pedrosa</p><p class="text-sm text-slate-400">Security Operations · Tier 1</p></div>
          </div>
          <div class="border-t border-slate-700 pt-5">
            <p class="text-xs font-medium uppercase tracking-widest text-emerald-300">Featured credential</p>
            <h2 class="mt-2 text-xl font-semibold text-white">PICSPro Certified Cyber Security Professional</h2>
            <p class="mt-2 text-sm leading-relaxed text-slate-400">CCSPP · Batch 5 · November 2026</p>
          </div>
          <div class="border-t border-slate-700 pt-5 text-sm leading-relaxed text-slate-300">
            Google Cybersecurity credential · TechBiz ethical hacking training · BS Information Technology
          </div>
        </aside>
      </div>
    </section>
    <section class="space-y-6" aria-labelledby="skills-heading">
      <div><p class="label">Technical capabilities</p><h2 id="skills-heading" class="heading-2 mt-2">Core security competencies</h2><p class="mt-3 text-slate-400">Tools and workflows from professional practice and controlled training environments.</p></div>
      <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
        <article v-for="skill in skills" :key="skill.title" class="card-glass space-y-3">
          <p class="text-xs font-mono tracking-widest text-emerald-300">{{ skill.code }}</p>
          <h3 class="text-xl font-semibold text-white">{{ skill.title }}</h3>
          <p class="leading-relaxed text-slate-300">{{ skill.description }}</p>
          <div class="flex flex-wrap gap-2"><span v-for="tool in skill.tools" :key="tool" class="rounded-full border border-slate-700 px-3 py-1 text-xs text-slate-300">{{ tool }}</span></div>
        </article>
      </div>
    </section>
    <section class="grid gap-5 lg:grid-cols-2" aria-label="Professional and technical evidence">
      <article class="card-glass space-y-4"><p class="label">01 / Professional practice</p><h2 class="heading-3">Security operations</h2><p class="body-text">Alert investigation, endpoint and vulnerability review, threat research and clear documentation in a Tier 1 SOC setting.</p><RouterLink to="/experience" class="inline-block font-semibold text-emerald-300 hover:underline">Review SOC responsibilities →</RouterLink></article>
      <article class="card-glass space-y-4"><p class="label">02 / Hands-on development</p><h2 class="heading-3">Security lab and ethical hacking</h2><p class="body-text">An isolated virtual SOC lab and authorized web application testing exercises complement my defensive security experience.</p><RouterLink to="/experience#projects" class="inline-block font-semibold text-emerald-300 hover:underline">Explore lab and projects →</RouterLink></article>
    </section>
  </div>
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router'
const skills = [
  { code: 'SOC / 01', title: 'Security monitoring & triage', description: 'Review security alerts, correlate relevant events, document findings and support escalation decisions.', tools: ['SIEM', 'XDR', 'Kibana', 'Wazuh (lab)'] },
  { code: 'ENDPOINT / 02', title: 'Endpoint security', description: 'Review endpoint detections and vulnerability findings; support investigation and reporting.', tools: ['ESET', 'WithSecure', 'EDR'] },
  { code: 'THREAT / 03', title: 'Threat intelligence', description: 'Research indicators, assess suspicious activity and build context to support alert analysis.', tools: ['IOC analysis', 'OSINT', 'Threat hunting'] },
  { code: 'APPSEC / 04', title: 'Web & application security', description: 'WAF monitoring exposure and authorized practice identifying common web application weaknesses.', tools: ['WAF', 'OWASP Top 10', 'DVWA', 'TryHackMe'] },
  { code: 'NETWORK / 05', title: 'Networking & systems', description: 'Network design, traffic analysis and isolated virtual environments for security practice.', tools: ['Linux', 'Windows', 'pfSense', 'Nmap', 'Wireshark'] },
  { code: 'IR / 06', title: 'Incident documentation', description: 'Produce structured security findings, vulnerability summaries and handoff notes while respecting confidentiality.', tools: ['Alert reporting', 'Evidence review', 'Escalation'] },
]
</script>
