<template>
<div class="section dashboard-home">
  <section class="hero-console">
    <div class="console-top"><span><i class="status-dot"></i> WORKSTATION / PORTFOLIO</span><span>PHILIPPINES · UTC+08</span></div>
    <div class="hero-layout">
      <div class="hero-copy">
        <div class="mono eyebrow"><span class="status-dot"></span> AVAILABLE FOR REMOTE OPPORTUNITIES</div>
        <p class="hero-kicker mono">~/profile/danry-pedrosa</p>
        <h1>Danry Y.<br/>Pedrosa<span class="accent">_</span></h1>
        <h2>L1 SOC Analyst <span class="accent">/</span> Cybersecurity Professional</h2>
        <p class="hero-description">BS Information Technology graduate with hands-on Tier 1 SOC experience in security monitoring, SIEM/XDR triage, endpoint security, threat intelligence, WAF monitoring and incident documentation.</p>
        <div class="hero-actions"><RouterLink to="/experience" class="btn-primary">Explore experience <span>↗</span></RouterLink><RouterLink to="/certifications" class="btn-secondary">Credential archive</RouterLink></div>
      </div>
      <aside class="terminal" aria-label="Interactive portfolio terminal">
        <div class="terminal-top"><span class="window-dots"><i></i><i></i><i></i></span><span>danry@sec-lab: ~</span><span>bash</span></div>
        <div class="terminal-body">
          <div class="terminal-profile"><img src="/portfolio-headshot.webp" alt="Danry Y. Pedrosa"/><div><span class="accent">danry@sec-lab</span><p>────────────────</p><p>OS: Garuda Linux</p><p>Focus: Blue Team / SOC</p><p>Lab: Wazuh · pfSense</p><p>Stack: SIEM · XDR · EDR</p></div></div>
          <p class="terminal-prompt"><span class="accent">danry@sec-lab</span>:~$ whoami</p>
          <p>Cybersecurity professional.<br/>Defend. Investigate. Document.</p>
          <div class="terminal-output" aria-live="polite">{{ output }}</div>
          <form class="terminal-form" @submit.prevent="run"><label for="terminal-input" class="accent">$</label><input id="terminal-input" v-model="command" autocomplete="off" spellcheck="false" placeholder="Type help" aria-label="Portfolio terminal command"/><button type="submit">RUN ↵</button></form>
          <div class="terminal-shortcuts"><button v-for="cmd in ['help','skills','certs','projects']" :key="cmd" type="button" @click="command=cmd; run()">{{cmd}}</button></div>
          <p class="terminal-note">Interactive portfolio demo · no system commands executed</p>
        </div>
      </aside>
    </div>
    <div class="console-bottom mono"><span>PROFILE / DYP</span><span>BLUE TEAM · DEFENSIVE SECURITY</span><span>2026</span></div>
  </section>
  <section class="metrics-strip" aria-label="Documented achievements">
    <RouterLink to="/certifications" class="metric"><span class="mono">01 / PARRY SECURITY</span><strong>100<span>%</span></strong><small>Final SOC operations exam</small></RouterLink>
    <RouterLink to="/certifications" class="metric"><span class="mono">02 / PARRY SECURITY</span><strong>8<span>/8</span></strong><small>Lab flags captured</small></RouterLink>
    <RouterLink to="/certifications" class="metric"><span class="mono">03 / TECHBIZ</span><strong>02</strong><small>Internships with distinction</small></RouterLink>
    <RouterLink to="/experience" class="metric"><span class="mono">04 / LMI CORPORATION</span><strong>500<span>h</span></strong><small>Completed training hours</small></RouterLink>
  </section>
  <section class="space-y-6"><div class="section-title"><div><p class="mono eyebrow">01 / CAPABILITIES</p><h2 class="heading-2">Security stack<span class="accent">.</span></h2></div><p>Professional exposure &amp; controlled labs</p></div>
    <div class="skill-grid"><article v-for="skill in skills" :key="skill.title" class="tech-card"><div class="card-code mono">{{skill.code}} <span>+</span></div><h3>{{skill.title}}</h3><p>{{skill.description}}</p><div class="tags"><span v-for="tool in skill.tools" :key="tool">{{tool}}</span></div></article></div>
  </section>
  <section class="feature-grid">
    <article class="tech-card"><p class="mono eyebrow">02 / PROFESSIONAL EXPERIENCE</p><h2 class="heading-3">Security operations</h2><p>Alert triage, endpoint and vulnerability review, threat research, reporting and escalation support.</p><RouterLink to="/experience" class="text-link">View experience ↗</RouterLink></article>
    <article class="tech-card"><p class="mono eyebrow">03 / LAB ENVIRONMENT</p><h2 class="heading-3">Virtual SOC architecture</h2><div class="network-mini" aria-label="Lab components"><span>pfSense</span><b>─</b><span>Wazuh</span><b>─</b><span>Endpoints</span></div><p>Isolated VirtualBox environment for Linux, Windows and defensive security practice.</p><RouterLink to="/experience#projects" class="text-link">View labs ↗</RouterLink></article>
  </section>
  <section class="feature-banner"><div><p class="mono eyebrow">04 / CREDENTIAL ARCHIVE</p><h2 class="heading-3">Training backed by evidence.</h2><p>PICSPro CCSPP · Google Cybersecurity · TechBiz · Cisco · SkillFront · Parry Security</p></div><RouterLink to="/certifications" class="btn-primary">Browse credentials ↗</RouterLink></section>
</div>
</template>
<script setup lang="ts">
import {ref} from 'vue'
import {RouterLink} from 'vue-router'
const command=ref(''),output=ref('Type help to explore this portfolio.')
const commands:Record<string,string>={help:'Commands: whoami, skills, certs, projects, contact, clear',whoami:'Danry Y. Pedrosa | L1 SOC Analyst | BS Information Technology',skills:'SIEM/XDR · Kibana · ESET · WithSecure · WAF · threat intelligence · Linux',certs:'PICSPro CCSPP · Google Cybersecurity · TechBiz SOC + Ethical Hacking · Cisco · SkillFront · Parry Security',projects:'Virtual SOC Lab: Wazuh, pfSense, Windows 11, Kali Linux · authorized OWASP/DVWA exercises',contact:'Email: danrypedrosa@gmail.com | See Contact for professional links.',clear:''}
function run(){const key=command.value.trim().toLowerCase();output.value=Object.hasOwn(commands,key)?commands[key]??'':'Unknown command. Type help.';command.value=''}
const skills=[
{code:'01 / SOC',title:'Monitoring & triage',description:'Review alerts, correlate events and document findings for escalation.',tools:['SIEM','XDR','Kibana','Wazuh (lab)']},
{code:'02 / ENDPOINT',title:'Endpoint security',description:'Review detections and vulnerability findings; support investigation and reporting.',tools:['ESET','WithSecure','EDR']},
{code:'03 / INTEL',title:'Threat intelligence',description:'Research indicators and contextualize suspicious activity.',tools:['IOC analysis','OSINT','Threat hunting']},
{code:'04 / APPSEC',title:'Application security',description:'WAF monitoring exposure and authorized web application testing practice.',tools:['WAF','OWASP Top 10','DVWA']},
{code:'05 / NETWORK',title:'Networking & systems',description:'Network simulation, traffic analysis and isolated virtual environments.',tools:['Linux','pfSense','Nmap','Wireshark']},
{code:'06 / RESPONSE',title:'Incident documentation',description:'Structured security findings, vulnerability summaries and handoff notes.',tools:['Evidence review','Reporting','Escalation']}]
</script>