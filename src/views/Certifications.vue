<template>
  <div class="section">
    <section class="page-intro"><p class="mono eyebrow">/home/danry/credentials</p><h1 class="heading-2">Credential archive<span class="accent">.</span></h1><p class="body-text">Professional credentials, internship completions, training courses and community education. Issuer verification links are provided where supplied.</p></section>
    <section class="credential-controls" aria-label="Filter credentials"><label class="search-box"><span aria-hidden="true">⌕</span><input v-model="query" placeholder="Search credentials or issuers" aria-label="Search credentials"/></label><div class="filter-list"><button v-for="filter in filters" :key="filter" type="button" :aria-pressed="selected===filter" :class="{selected:selected===filter}" @click="selected=filter">{{filter}}</button></div></section>
    <p class="mono result-count">{{filtered.length}} / {{items.length}} RECORDS</p>
    <section class="credential-grid" aria-label="Credential results">
      <article v-for="item in filtered" :key="item.title" class="tech-card credential-card">
        <div class="card-code mono"><span>{{item.category}}</span><span>{{item.date}}</span></div>
        <a v-if="item.image && !missing.has(item.image)" :href="item.image" target="_blank" rel="noopener noreferrer" class="credential-image"><img :src="item.image" :alt="item.title+' certificate'" loading="lazy" @error="missing.add(item.image)"/></a>
        <div v-else class="credential-emblem" aria-hidden="true"><span class="emblem-symbol">[ {{item.mark}} ]</span><span>{{item.issuer}}</span></div>
        <p class="mono eyebrow">{{item.issuer}}</p><h2>{{item.title}}</h2><p>{{item.detail}}</p>
        <div class="credential-links"><a v-if="item.verify" :href="item.verify" target="_blank" rel="noopener noreferrer" class="text-link">Issuer verification ↗</a><a v-if="item.image && !missing.has(item.image)" :href="item.image" target="_blank" rel="noopener noreferrer" class="text-link">View certificate ↗</a><span v-else class="mono evidence-note">Certificate image not hosted</span></div>
      </article>
    </section>
    <p v-if="!filtered.length" class="body-text">No matching credentials. Try a different search.</p>
  </div>
</template>
<script setup lang="ts">
import {computed,ref,reactive} from 'vue'
type Credential={title:string;issuer:string;category:string;date:string;detail:string;mark:string;image?:string;verify?:string}
const path='/certificates/'
const items:Credential[]=[
{title:'PICSPro Certified Cyber Security Professional',issuer:'PICSPro',category:'Professional',date:'23 NOV 2026',detail:'Certified Cyber Security Professional Program (CCSPP), Batch 5. Certificate of completion recognizing the holder as a PICSPro Certified Cyber Security Professional.',mark:'CCSPP',image:path+"Danry%20Y.%20Pedrosa%20(1).png"},
{title:'Google Cybersecurity Professional Certificate',issuer:'Google · Coursera',category:'Professional',date:'02 NOV 2026',detail:'Nine-course professional certificate covering Linux, SQL, Python, SIEM, IDS, security risk, detection and response.',mark:'GOOGLE',image:path+"Coursera%20Q8W7VIEUQR2X_page-0001.jpg",verify:'https://coursera.org/verify/professional-cert/Q8W7VIEUQR2X'},
{title:'SOC Analyst Internship',issuer:'TechBiz Security Academy',category:'Internship',date:'26 NOV 2026',detail:'Security Operations Center (SOC) — Blue Team. Completed practical labs, assessments and projects with distinction.',mark:'SOC',image:path+"Certificate%20CERT-2026-00527%20%E2%80%94%20TechBiz%20Security%20Academy_page-0001.jpg",verify:'https://academy.techbiz-sec.com/verify/CERT-2026-00527'},
{title:'Certified Ethical Hacking (CEH) — Penetration Testing Internship',issuer:'TechBiz Security Academy',category:'Internship',date:'26 NOV 2026',detail:'Completed the TechBiz internship with distinction. This is an internship completion, not an EC-Council CEH credential.',mark:'APPSEC',image:path+"Certificate%20CERT-2026-00623%20%E2%80%94%20TechBiz%20Security%20Academy_page-0001.jpg",verify:'https://academy.techbiz-sec.com/verify/CERT-2026-00623'},
{title:'SOC Analyst Operations',issuer:'Parry Security',category:'Training',date:'2026',detail:'One-week program: full marks on all eight quizzes, 8/8 lab flags and 100% final exam. Covers triage, log analysis, response, escalation, SOAR and threat hunting.',mark:'100%',image:path+"SOC%20Analyst%20Operations%20%C2%B7%20Complete%201-Week%20Program%20%E2%80%94%20Parry%20Security_page-0001.jpg"},
{title:'ISO/IEC 27001:2022 Information Security Associate™',issuer:'SkillFront',category:'Professional',date:'13 NOV 2025',detail:'Information security management standards and knowledge assessment.',mark:'ISO',image:path+'SkillFront-ISO27001-2022-Associate.jpeg'},
{title:'Ethical Hacker',issuer:'Cisco Networking Academy',category:'Training',date:'27 SEP 2026',detail:'Cisco Networking Academy course completion.',mark:'NETACAD',image:path+"Ethical_Hacker_certificate_danrypedrosa-gmail-com_626fc2d1-6e48-4f9d-a955-dbbfcbf5db82_page-0001.jpg"},
{title:'500-hour On-the-Job Training Program',issuer:'LMI Corporation',category:'Internship',date:'10 APR 2026',detail:'Completed 500 hours of training from January 28 to April 10, 2026.',mark:'500H',image:path+"image.png"},
{title:'CCNA: Switching, Routing, and Wireless Essentials',issuer:'Cisco Networking Academy · University of St. La Salle',category:'Training',date:'15 JUN 2025',detail:'Networking Academy course completion; not the CCNA certification exam.',mark:'NETACAD',image:path+'CCNA-_Switching-_Routing-_and_Wireless_Essentials_certificate_danrypedrosa-gmail-com_a2eb6d16-7eeb-4cb8-8a16-bb11c8638ec4_page-0001.jpg'},
{title:'Getting Started with Cisco Packet Tracer',issuer:'Cisco Networking Academy',category:'Training',date:'05 FEB 2026',detail:'Network simulation course completion.',mark:'NETACAD',image:path+'Getting_Started_with_Cisco_Packet_Tracer_certificate_danrypedrosa-gmail-com_8e6b69b2-59aa-4fcc-96d9-ad8497c5d125_page-0001.jpg'},
{title:'Introduction to Cybersecurity',issuer:'Cisco Networking Academy',category:'Training',date:'24 AUG 2025',detail:'Cybersecurity fundamentals course completion.',mark:'NETACAD',image:path+'Introduction_to_Cybersecurity_certificate_danrypedrosa-gmail-com_bf82ad02-039c-405c-8143-2152e72f67de_page-0001.jpg'},
{title:'Introduction to Data Science',issuer:'Cisco Networking Academy',category:'Training',date:'03 FEB 2026',detail:'Data science fundamentals course completion.',mark:'NETACAD',image:path+'Introduction_to_Data_Science_certificate_danrypedrosa-gmail-com_b3b2bd24-5325-4999-9335-332747ba6f17_page-0001.jpg'},
{title:'Networking Basics',issuer:'Cisco Networking Academy',category:'Training',date:'23 FEB 2026',detail:'Networking fundamentals course completion.',mark:'NETACAD',image:path+'Networking_Basics_certificate_danrypedrosa-gmail-com_ebb8c804-4e56-474b-9286-987a20c04d12_page-0001.jpg'},
{title:'Networking Devices and Initial Configuration',issuer:'Cisco Networking Academy',category:'Training',date:'19 MAR 2026',detail:'Network device configuration course completion.',mark:'NETACAD',image:path+'Networking_Devices_and_Initial_Configuration_certificate_danrypedrosa-gmail-com_462df49e-31f8-4953-935e-e8a2eafa4bb6_page-0001.jpg'},
{title:'PICSPro Member Certificate',issuer:'PICSPro',category:'Community',date:'',detail:'Professional community membership.',mark:'PICS',image:path+'PICSPro-Member-Certificate.jpeg'},
{title:'Kuentuhang Cybersecurity: Your First Steps',issuer:'PICSPro',category:'Community',date:'',detail:'Cybersecurity fundamentals seminar.',mark:'PICS',image:path+'PICSPro-Kuentuhang-Cybersecurity-Basics.jpeg'},
{title:'Kuentuhang Cybersecurity: AI-Ready Data Management',issuer:'PICSPro',category:'Community',date:'',detail:'Data management and security seminar.',mark:'PICS',image:path+'PICSPro-Kuentuhang-AI-Data-Management.jpeg'},
{title:'Kuentuhang Cybersecurity: Building True Cyber Resilience',issuer:'PICSPro',category:'Community',date:'',detail:'Cyber resilience seminar.',mark:'PICS',image:path+'PICSPro-Kuentuhang-Cyber-Resilience.jpeg'},
{title:'State Sync: React',issuer:'GDG',category:'Community',date:'',detail:'Frontend development community education.',mark:'GDG',image:path+'GDG-State-Sync-React.jpeg'},
{title:'Cybersecurity for National Security',issuer:'La Salle',category:'Community',date:'',detail:'Cybersecurity seminar.',mark:'USLS',image:path+'Lasalle-Cybersecurity-National-Security.jpeg'}
]
const filters=['All','Professional','Internship','Training','Community']
const selected=ref('All'),query=ref(''),missing=reactive(new Set<string>())
const filtered=computed(()=>items.filter(i=>(selected.value==='All'||i.category===selected.value)&&[i.title,i.issuer,i.detail].join(' ').toLowerCase().includes(query.value.trim().toLowerCase())))
</script>