---
layout: default
title: 연혁
permalink: /history/
---
<section class="bg-gradient-to-br from-bacchus-600 to-bacchus-800 py-16 md:py-24">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h1 class="text-4xl md:text-5xl font-bold text-white mb-4">연혁</h1>
        <p class="text-bacchus-100 text-lg">학과 관리자에서 Access, Bacchus로</p>
    </div>
</section>

<section class="py-12 bg-gray-50 border-b border-gray-200">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-gray-700 space-y-3">
        <p>바쿠스는 서울대학교 컴퓨터공학부의 시스템 관리자 그룹입니다. 관리자 모임이 스스로 고른 첫 이름 'Access'를 쓰기 시작한 2001년 3월 11일을 기원으로 삼습니다. 2002년 4월 12일에 이름을 Bacchus로 바꿨고, 같은 모임이 지금까지 이어지고 있습니다.</p>
        <p class="text-sm text-gray-500">스누씨에 남아 있는 글을 2026년 11월에 조사해 정리한 기록입니다. 새로 확인되는 것이 있으면 고칩니다.</p>
    </div>
</section>

<section class="py-16 md:py-24">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
        {% for era in site.data.history %}
        <div class="mb-12">
            <h2 class="text-2xl font-bold text-gray-900 mb-6 flex flex-wrap items-center gap-3">
                <span class="{% if forloop.last %}bg-bacchus-600{% else %}bg-gray-700{% endif %} text-white text-lg px-3 py-1 rounded-lg">{{ era.years }}</span>
                {{ era.era }}
            </h2>
            <div class="space-y-4">
                {% for entry in era.entries %}
                <div class="{% if entry.mark %}bg-bacchus-50 border-bacchus-200{% else %}bg-white border-gray-200{% endif %} border rounded-2xl p-6 md:flex md:gap-6">
                    <div class="md:w-28 flex-shrink-0 text-sm font-semibold text-bacchus-700 mb-1 md:mb-0 md:pt-0.5">{{ entry.date }}</div>
                    <p class="text-gray-700">{{ entry.text }}</p>
                </div>
                {% endfor %}
            </div>
        </div>
        {% endfor %}
    </div>
</section>
