---
layout: default
title: 서비스
permalink: /services/
---
<section class="bg-gradient-to-br from-bacchus-600 to-bacchus-800 py-16 md:py-24">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h1 class="text-4xl md:text-5xl font-bold text-white mb-4">서비스</h1>
        <p class="text-bacchus-100 text-lg">바쿠스가 운영하는 서비스</p>
    </div>
</section>

<section class="py-12 bg-amber-50 border-b border-amber-200">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-start">
            <svg class="w-6 h-6 text-amber-600 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            <div class="ml-4">
                <h3 class="text-lg font-semibold text-amber-800 mb-2">문의</h3>
                <p class="text-amber-700 mb-3">도움이 필요하면 <a href="mailto:contact@bacchus.snucse.org" class="font-bold underline hover:text-amber-900">contact@bacchus.snucse.org</a>로 최소한 일주일의 기간을 두고 요청해 주십시오.</p>
                <p class="text-sm text-amber-600">바쿠스는 근로 장학생 집단이 아니므로 행정실에서 근무하지 않으며 출퇴근을 하지도 않습니다.</p>
            </div>
        </div>
    </div>
</section>

<section class="py-16 md:py-24">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 gap-8">
            {% for service in site.data.services %}
            <div class="bg-white border border-gray-200 rounded-2xl p-6 md:p-8 flex flex-col">
                <h2 class="text-xl font-bold text-gray-900 mb-3 flex flex-wrap items-center gap-2">
                    {{ service.name }}
                    {% if service.badge %}<span class="px-2 py-0.5 bg-bacchus-100 text-bacchus-700 text-xs font-medium rounded-full">{{ service.badge }}</span>{% endif %}
                </h2>
                <p class="text-gray-600 mb-4">{{ service.summary }}</p>
                <ul class="space-y-2 mb-4">
                    {% for detail in service.details %}
                    <li class="bg-gray-50 rounded-lg px-4 py-3 text-sm text-gray-600">{{ detail }}</li>
                    {% endfor %}
                </ul>
                {% if service.links %}
                <div class="mt-auto flex flex-wrap gap-3">
                    {% for link in service.links %}
                    <a href="{{ link.url }}" target="_blank" rel="noopener" class="inline-flex items-center px-4 py-2 {% if forloop.first %}bg-bacchus-600 text-white hover:bg-bacchus-700{% else %}border border-gray-300 text-gray-700 hover:bg-gray-50{% endif %} text-sm font-semibold rounded-lg transition">
                        {{ link.label }}
                        <svg class="w-4 h-4 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
                    </a>
                    {% endfor %}
                </div>
                {% endif %}
            </div>
            {% endfor %}
        </div>
    </div>
</section>
