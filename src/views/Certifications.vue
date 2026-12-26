<template>
  <div class="section">
    <!-- Header Section -->
    <section class="text-center space-y-4">
      <h1 class="heading-2">Certifications</h1>
      <p class="mx-auto max-w-2xl text-lg text-slate-400">
        Professional credentials and training that validate my expertise in cybersecurity, networking, and information security management.
      </p>
    </section>

    <!-- Certification Grid -->
    <section class="grid gap-8 md:grid-cols-2">
      <div
        v-for="cert in certifications"
        :key="cert.provider"
        class="glow-border card-glass cursor-pointer transition-all duration-300 hover:scale-[1.02] hover:border-cyan-500/50 hover:shadow-lg hover:shadow-cyan-500/20"
        @click="openModal(cert)"
      >
        <div class="flex items-start justify-between gap-4 mb-6">
          <div class="space-y-2">
            <div class="flex items-center gap-3">
              <span class="inline-flex items-center justify-center h-10 w-10 rounded-full bg-cyan-400/10 text-cyan-400 text-lg font-bold">{{ cert.provider.charAt(0) }}</span>
              <div>
                <h3 class="text-xl font-semibold text-white">{{ cert.provider }}</h3>
                <p class="text-sm text-slate-400">{{ cert.certificates.length }} Certificate{{ cert.certificates.length > 1 ? 's' : '' }}</p>
              </div>
            </div>
          </div>
          <span class="inline-flex items-center rounded-full bg-cyan-400/10 px-3 py-1 text-xs font-medium uppercase tracking-[0.25em] text-cyan-300">{{ cert.certificates[0]?.tags[0] ?? 'Credential' }}</span>
        </div>
        <p class="text-slate-300 leading-relaxed mb-4">
          {{ cert.description }}
        </p>
        <div class="flex flex-wrap gap-2">
          <span
            v-for="tag in [...new Set(cert.certificates.flatMap(c => c.tags))]"
            :key="tag"
            class="inline-flex items-center rounded-full bg-slate-800/50 px-3 py-1 text-xs text-slate-300"
          >
            {{ tag }}
          </span>
        </div>
      </div>
    </section>

    <!-- Modal -->
    <Transition name="modal" appear>
      <div
        v-if="isModalOpen"
        class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 backdrop-blur-sm"
        @click="closeModal"
      >
        <div
          class="relative max-w-4xl w-full mx-4 max-h-[90vh] overflow-y-auto bg-slate-900/95 border border-slate-800/70 rounded-3xl p-8 shadow-2xl"
          @click.stop
        >
          <!-- Close Button -->
          <button
            class="absolute top-4 right-4 text-slate-400 hover:text-white transition-colors"
            @click="closeModal"
          >
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>

          <!-- Modal Content -->
          <div v-if="selectedProvider" class="space-y-6">
            <!-- Image Preview -->
            <div v-if="selectedImage" class="flex flex-col items-center gap-4 pt-6">
              <button type="button" class="absolute left-4 top-4 text-slate-300" @click="backToCertificates">← Back</button>
              <h3 class="text-center text-xl font-semibold text-white">{{ selectedCertificate?.name }}</h3>
              <p v-if="selectedCertificate?.date" class="text-sm text-slate-400">{{ selectedCertificate.date }}</p>
              <img v-if="!imageError" :key="selectedImage" :src="selectedImage" :alt="selectedCertificate?.name ?? 'Certificate'" class="w-full max-h-[65vh] object-contain rounded-lg" @error="imageError = true" />
              <p v-else class="text-center text-slate-400 py-8">Certificate image is currently unavailable.</p>
              <a v-if="!imageError" :href="selectedImage" target="_blank" rel="noopener noreferrer" class="text-cyan-300 underline">Open full-size certificate</a>
              <a v-if="selectedCertificate?.verifyUrl" :href="selectedCertificate.verifyUrl" target="_blank" rel="noopener noreferrer" class="text-cyan-300 underline">Verify credential with issuer</a>
            </div>
            <div v-else>
              <div class="text-center space-y-4">
                <h2 class="text-3xl font-semibold text-white">{{ selectedProvider.provider }}</h2>
                <p class="text-slate-300 leading-relaxed">{{ selectedProvider.description }}</p>
              </div>

              <!-- Certificates Grid -->
              <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
                <div
                  v-for="certificate in selectedProvider.certificates"
                  :key="certificate.name"
                  class="card-glass cursor-pointer transition-all duration-300 hover:scale-105 hover:border-cyan-500/50 hover:shadow-lg hover:shadow-cyan-500/20"
                  @click="handleCertificateClick(certificate)"
                >
                  <div class="space-y-4">
                    <img v-if="certificate.type === 'image'" :src="certificate.url" :alt="certificate.name" loading="lazy" class="w-full h-36 object-contain rounded-lg bg-slate-950/40" @error="($event.target as HTMLImageElement).style.display = 'none'" />
                    <div class="flex items-center justify-between gap-2">
                      <h3 class="text-lg font-semibold text-white">{{ certificate.name }}</h3>
                      <span class="text-xs uppercase tracking-[0.25em] text-cyan-400">{{ certificate.type }}</span>
                    </div>
                    <p v-if="certificate.date" class="text-xs text-slate-400">{{ certificate.date }}</p>
                    <div class="flex flex-wrap gap-2">
                      <span
                        v-for="tag in certificate.tags"
                        :key="tag"
                        class="inline-flex items-center rounded-full bg-slate-800/50 px-2 py-1 text-xs text-slate-300"
                      >
                        {{ tag }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface Certificate {
  name: string
  type: 'pdf' | 'image' | 'link'
  url: string
  tags: string[]
  date?: string
  verifyUrl?: string
}

interface CertificationProvider {
  provider: string
  description: string
  certificates: Certificate[]
}

const certifications = ref<CertificationProvider[]>([
  {
    provider: 'Cisco Networking Academy',
    description: 'Completed comprehensive training in networking fundamentals, cybersecurity principles, and ethical hacking methodologies through Cisco\'s renowned certification program.',
    certificates: [
      {
        "name": "Ethical Hacker",
        "type": "image",
        "url": "/certificates/cisco-ethical-hacker.webp",
        "tags": [
          "Ethical Hacking",
          "Cisco",
          "Security"
        ],
        "date": "September 27, 2026"
      },
      {
        name: 'CCNA: Switching, Routing, and Wireless Essentials',
        type: 'image',
        url: '/certificates/CCNA-_Switching-_Routing-_and_Wireless_Essentials_certificate_danrypedrosa-gmail-com_a2eb6d16-7eeb-4cb8-8a16-bb11c8638ec4_page-0001.jpg',
        tags: ['Networking', 'Security', 'Cisco', 'CCNA']
      },
      {
        name: 'Getting Started with Cisco Packet Tracer',
        type: 'image',
        url: '/certificates/Getting_Started_with_Cisco_Packet_Tracer_certificate_danrypedrosa-gmail-com_8e6b69b2-59aa-4fcc-96d9-ad8497c5d125_page-0001.jpg',
        tags: ['Networking', 'Tools', 'Cisco']
      },
      {
        name: 'Introduction to Cybersecurity',
        type: 'image',
        url: '/certificates/Introduction_to_Cybersecurity_certificate_danrypedrosa-gmail-com_bf82ad02-039c-405c-8143-2152e72f67de_page-0001.jpg',
        tags: ['Security', 'Cybersecurity', 'Cisco']
      },
      {
        name: 'Introduction to Data Science',
        type: 'image',
        url: '/certificates/Introduction_to_Data_Science_certificate_danrypedrosa-gmail-com_b3b2bd24-5325-4999-9335-332747ba6f17_page-0001.jpg',
        tags: ['Data Science', 'Analytics', 'Cisco']
      },
      {
        name: 'Networking Basics',
        type: 'image',
        url: '/certificates/Networking_Basics_certificate_danrypedrosa-gmail-com_ebb8c804-4e56-474b-9286-987a20c04d12_page-0001.jpg',
        tags: ['Networking', 'Basics', 'Cisco']
      },
      {
        name: 'Networking Devices and Initial Configuration',
        type: 'image',
        url: '/certificates/Networking_Devices_and_Initial_Configuration_certificate_danrypedrosa-gmail-com_462df49e-31f8-4953-935e-e8a2eafa4bb6_page-0001.jpg',
        tags: ['Networking', 'Configuration', 'Cisco']
      }
    ]
  },
  {
    provider: 'SkillFront',
    description: 'Certified in international standards for information security management systems, including risk assessment, control implementation, and compliance frameworks.',
    certificates: [
      {
        name: 'ISO/IEC 27001:2022 Associate',
        type: 'image',
        url: '/certificates/SkillFront-ISO27001-2022-Associate.jpeg',
        tags: ['Risk Management', 'Compliance', 'Standards']
      }
    ]
  },
  {
    provider: 'PICSPro',
    description: 'PICSPro Certified Cyber Security Professional Program (CCSPP) and five Essentials Training certificates completed in partnership with Angel T. Redoble and Associates CISO as a Service, alongside membership and continuing professional development.',
    certificates: [
      {
        "name": "Certified Cyber Security Professional Program (CCSPP) – Batch 5",
        "type": "image",
        "url": "/certificates/picspro-ccspp.webp",
        "tags": [
          "Cybersecurity",
          "Professional Training"
        ],
        "date": "November 23, 2026"
      },
      {
        "name": "Cybersecurity Operations Center Essentials Training",
        "type": "image",
        "url": "/certificates/picspro-cybersecurity-operations-center-essentials.webp",
        "tags": [
          "SOC",
          "Security Operations",
          "Professional Training"
        ],
        "date": "November 13, 2026"
      },
      {
        "name": "Threat Intelligence Essentials Training",
        "type": "image",
        "url": "/certificates/picspro-threat-intelligence-essentials.webp",
        "tags": [
          "Threat Intelligence",
          "Cybersecurity",
          "Professional Training"
        ],
        "date": "November 13, 2026"
      },
      {
        "name": "Governance, Risk Management, and Compliance Essentials Training",
        "type": "image",
        "url": "/certificates/picspro-grc-essentials.webp",
        "tags": [
          "GRC",
          "Risk Management",
          "Compliance"
        ],
        "date": "November 13, 2026"
      },
      {
        "name": "Cybersecurity Fundamentals Essentials Training",
        "type": "image",
        "url": "/certificates/picspro-cybersecurity-fundamentals-essentials.webp",
        "tags": [
          "Cybersecurity",
          "Fundamentals",
          "Professional Training"
        ],
        "date": "November 13, 2026"
      },
      {
        "name": "Cybersecurity Solutions Fundamentals Essentials Training",
        "type": "image",
        "url": "/certificates/picspro-cybersecurity-solutions-fundamentals-essentials.webp",
        "tags": [
          "Security Solutions",
          "Cybersecurity",
          "Professional Training"
        ],
        "date": "November 13, 2026"
      },
      {
        name: 'PICSPro Member Certificate',
        type: 'image',
        url: '/certificates/PICSPro-Member-Certificate.jpeg',
        tags: ['Membership', 'Professional Development', 'Knowledge Sharing']
      },
      {
        name: 'Kuentuhang Cybersecurity: Your First Steps',
        type: 'image',
        url: '/certificates/PICSPro-Kuentuhang-Cybersecurity-Basics.jpeg',
        tags: ['Cybersecurity', 'Fundamentals', 'Training']
      },
      {
        name: 'Kuentuhang Cybersecurity: AI-Ready Data Management',
        type: 'image',
        url: '/certificates/PICSPro-Kuentuhang-AI-Data-Management.jpeg',
        tags: ['Data Management', 'AI Security', 'Training']
      },
      {
        name: 'Kuentuhang Cybersecurity: Building True Cyber Resilience',
        type: 'image',
        url: '/certificates/PICSPro-Kuentuhang-Cyber-Resilience.jpeg',
        tags: ['Cyber Resilience', 'Security Strategy', 'Training']
      }
    ]
  },
  {
    provider: "Google / Coursera",
    description: "Google Cybersecurity Professional Certificate covering security operations, Linux, SQL, Python, SIEM and incident response.",
    certificates: [
      {
        "name": "Google Cybersecurity Professional Certificate",
        "type": "image",
        "url": "/certificates/google-cybersecurity.webp",
        "tags": [
          "Cybersecurity",
          "SIEM",
          "Linux",
          "Python"
        ],
        "date": "November 2, 2026",
        "verifyUrl": "https://coursera.org/verify/professional-cert/Q8W7VIEUQR2X"
      }
    ]
  },
  {
    provider: "TechBiz Security Academy",
    description: "Hands-on internship training in blue-team security operations and penetration testing.",
    certificates: [
      {
        "name": "SOC Analyst Internship",
        "type": "image",
        "url": "/certificates/techbiz-soc-analyst.webp",
        "tags": [
          "SOC",
          "Blue Team",
          "Security Operations"
        ],
        "date": "November 26, 2026",
        "verifyUrl": "https://academy.techbiz-sec.com/verify/CERT-2026-00527"
      },
      {
        "name": "Certified Ethical Hacking – Penetration Testing Internship",
        "type": "image",
        "url": "/certificates/techbiz-ethical-hacking.webp",
        "tags": [
          "Ethical Hacking",
          "Penetration Testing",
          "Internship"
        ],
        "date": "November 26, 2026",
        "verifyUrl": "https://academy.techbiz-sec.com/verify/CERT-2026-00623"
      }
    ]
  },
  {
    provider: "Parry Security",
    description: "Completed the SOC Analyst Operations one-week program with full marks on all eight quizzes, all eight lab flags, and the final exam.",
    certificates: [
      {
        "name": "SOC Analyst Operations",
        "type": "image",
        "url": "/certificates/parry-soc-operations.webp",
        "tags": [
          "SOC",
          "Alert Triage",
          "Threat Hunting"
        ],
        "date": "2026"
      }
    ]
  },
  {
    provider: "LMI Corporation",
    description: "Completed 500 hours of on-the-job training from January 28 to April 10, 2026.",
    certificates: [
      {
        "name": "500-Hour On-the-Job Training Certificate",
        "type": "image",
        "url": "/certificates/lmi-ojt.webp",
        "tags": [
          "Internship",
          "500 Hours"
        ],
        "date": "April 10, 2026"
      }
    ]
  },
  {
    provider: 'Others',
    description: 'Additional professional certifications and training from various institutions and organizations.',
    certificates: [
      {
        name: 'State Sync: React (GDG)',
        type: 'image',
        url: '/certificates/GDG-State-Sync-React.jpeg',
        tags: ['React', 'Frontend', 'Google Developers']
      },
      {
        name: 'Cybersecurity for National Security (La Salle)',
        type: 'image',
        url: '/certificates/Lasalle-Cybersecurity-National-Security.jpeg',
        tags: ['Cybersecurity', 'National Security', 'Seminar']
      }
    ]
  }
])

const isModalOpen = ref(false)
const selectedProvider = ref<CertificationProvider | null>(null)
const selectedImage = ref<string | null>(null)
const selectedCertificate = ref<Certificate | null>(null)
const imageError = ref(false)
const backToCertificates = () => {
  selectedImage.value = null
  selectedCertificate.value = null
  imageError.value = false
}

const openModal = (provider: CertificationProvider) => {
  selectedProvider.value = provider
  isModalOpen.value = true
}

const closeModal = () => {
  isModalOpen.value = false
  selectedProvider.value = null
  backToCertificates()
}

const handleCertificateClick = (certificate: Certificate) => {
  if (certificate.type === 'link') {
    window.open(certificate.url, '_blank', 'noopener,noreferrer')
  } else if (certificate.type === 'pdf') {
    window.open(certificate.url, '_blank', 'noopener,noreferrer')
  } else if (certificate.type === 'image') {
    selectedCertificate.value = certificate
    imageError.value = false
    selectedImage.value = certificate.url
  }
}

const handleKeydown = (event: KeyboardEvent) => {
  if (event.key === 'Escape' && isModalOpen.value) {
    closeModal()
  }
}

onMounted(() => {
  document.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown)
})
</script>
