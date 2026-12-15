<template>
  <div class="section">
    <section class="page-intro">
      <p class="mono eyebrow">/home/danry/experience</p>
      <h1 class="heading-2">Experience<span class="accent">.</span></h1>
      <p class="body-text">Hands-on security operations, structured cybersecurity training and independent lab work. Professional responsibilities are separated from academic projects and ongoing learning.</p>
    </section>
    <section class="space-y-6" aria-labelledby="professional-heading">
      <h2 id="professional-heading" class="heading-3">Professional &amp; practical training</h2>
      <article v-for="role in roles" :key="role.title" class="card-glass space-y-5">
        <div class="flex flex-wrap items-start justify-between gap-4">
          <div class="space-y-2"><p class="label">{{ role.organization }}</p><h3 class="heading-3">{{ role.title }}</h3><p class="text-sm text-emerald-300">{{ role.context }}</p></div>
          <span class="rounded-full border border-slate-700 px-4 py-2 text-sm text-slate-300">{{ role.period }}</span>
        </div>
        <p class="body-text">{{ role.summary }}</p>
        <ul class="list-disc space-y-2 pl-5 leading-relaxed text-slate-300"><li v-for="item in role.responsibilities" :key="item">{{ item }}</li></ul>
        <div class="flex flex-wrap gap-2"><span v-for="tag in role.tags" :key="tag" class="rounded-full bg-slate-800 px-3 py-1 text-xs text-slate-300">{{ tag }}</span></div>
      </article>
      <p class="text-sm leading-relaxed text-slate-400">Confidentiality: descriptions are generalized. No client identifiers, internal incident records, screenshots or proprietary infrastructure details are published.</p>
    </section>
    <section id="projects" class="scroll-mt-28 space-y-6" aria-labelledby="projects-heading">
      <div><p class="label">Technical portfolio</p><h2 id="projects-heading" class="heading-3 mt-2">Labs, projects &amp; challenges</h2></div>
      <div class="grid gap-5 md:grid-cols-2">
        <article v-for="project in projects" :key="project.title" class="card-glass space-y-4">
          <p class="text-xs font-semibold uppercase tracking-widest text-emerald-300">{{ project.category }}</p>
          <h3 class="text-xl font-semibold text-white">{{ project.title }}</h3>
          <p class="leading-relaxed text-slate-300">{{ project.description }}</p>
          <div class="flex flex-wrap gap-2"><span v-for="tag in project.tags" :key="tag" class="rounded-full border border-slate-700 px-3 py-1 text-xs text-slate-300">{{ tag }}</span></div>
        </article>
      </div>
    </section>
    <section class="card-glass space-y-4">
      <p class="label">Continuing development</p>
      <h2 class="heading-3">Malware analysis &amp; detection engineering</h2>
      <p class="body-text">Currently developing skills in static analysis, sandbox report interpretation, indicators of compromise and detection logic using synthetic or controlled training artifacts.</p>
      <p class="text-sm text-slate-400">Learning focus: Sigma, YARA, Velociraptor, CAPE and Zeek. These are ongoing study areas, not claims of production expertise.</p>
      <RouterLink to="/certifications" class="btn-secondary">Explore certifications</RouterLink>
    </section>
  </div>
</template>

<script setup lang="ts">
import { RouterLink } from 'vue-router'
const roles = [
  {
    title: 'L1 SOC Analyst', organization: 'PICSPro / ATRA × NSCMI', context: 'Tier 1 security operations · internship engagement', period: '2026',
    summary: 'Supported first-line security monitoring and investigation workflows in a supervised SOC environment.',
    responsibilities: [
      'Reviewed SIEM and XDR alerts, investigated relevant event context and documented findings for review or escalation.',
      'Worked with Kibana, ESET and WithSecure to review security events, endpoint detections and vulnerability information.',
      'Supported threat intelligence research and threat hunting activities through indicator validation and contextual analysis.',
      'Reviewed web application firewall and secure remote access-related security events as part of operational tasks.',
      'Prepared security reports, vulnerability summaries and investigation notes while maintaining client confidentiality.'
    ],
    tags: ['SIEM', 'XDR', 'Kibana', 'ESET', 'WithSecure', 'WAF', 'Threat intelligence', 'Reporting']
  },
  {
    title: 'Ethical Hacking Intern', organization: 'TechBiz', context: 'Authorized offensive security training · completed with distinction', period: 'Nov 2026',
    summary: 'Completed hands-on security training focused on common web application weaknesses, reconnaissance and security testing fundamentals.',
    responsibilities: [
      'Practiced OWASP Top 10 concepts in controlled, intentionally vulnerable environments such as DVWA.',
      'Completed TryHackMe exercises involving Nmap, reconnaissance, OSINT and Shodan.',
      'Developed familiarity with vulnerability identification, responsible testing and technical findings documentation.'
    ],
    tags: ['OWASP Top 10', 'DVWA', 'TryHackMe', 'Nmap', 'OSINT', 'Shodan']
  },
  { title: 'SOC Analyst Intern', organization: 'TechBiz Security Academy', context: 'Blue Team training · completed with distinction', period: 'Nov 2026', summary: 'Completed the Security Operations Center internship requirements, including practical laboratories, assessments and projects.', responsibilities: ['Completed the SOC Analyst internship with distinction.'], tags: ['SOC', 'Blue Team', 'Practical labs'] },
  { title: 'SOC Analyst Operations', organization: 'Parry Security', context: 'One-week cybersecurity internship program', period: '2026', summary: 'Completed all eight quizzes with full marks, captured every lab flag and achieved 100% on the final examination.', responsibilities: ['Covered SOC roles, alert triage, detection sources, log analysis, investigation, incident response, escalation, documentation, metrics, playbooks, SOAR and threat hunting.'], tags: ['100% final exam', '8/8 lab flags', 'SOC operations'] },
  { title: 'On-the-Job Training', organization: 'LMI Corporation', context: '500-hour training completion', period: 'Jan – Apr 2026', summary: 'Completed 500 hours of training from January 28 to April 10, 2026.', responsibilities: [], tags: ['500 hours', 'Training completion'] }
]
const projects = [
  { category: 'Independent lab', title: 'Virtual SOC environment', description: 'Built an isolated VirtualBox environment for defensive security practice using Wazuh, Windows 11, Kali Linux and pfSense. The environment supports experimentation with telemetry, alert review and network segmentation.', tags: ['VirtualBox', 'Wazuh SIEM', 'pfSense', 'Windows 11', 'Kali Linux'] },
  { category: 'Authorized training', title: 'Web application security practice', description: 'Used intentionally vulnerable applications and guided training rooms to explore web security concepts and reconnaissance in controlled environments.', tags: ['DVWA', 'OWASP', 'TryHackMe'] },
  { category: 'Competition · 2025', title: 'Hack4Gov 2025', description: 'Participated in a cybersecurity competition focused on vulnerability research, collaborative analysis and problem solving under pressure.', tags: ['Cybersecurity competition', 'Team collaboration'] },
  { category: 'Academic project · 2024', title: 'Cisco network simulation', description: 'Designed Cisco Packet Tracer network topologies with an emphasis on routing, switching and secure configuration.', tags: ['Cisco Packet Tracer', 'Routing', 'Switching'] },
  { category: 'Academic projects · 2023–2024', title: 'Web application development', description: 'Built applications involving authentication, Firebase integration and Flutter interfaces, with attention to secure development practices.', tags: ['Firebase', 'Flutter', 'Authentication'] }
]
</script>
