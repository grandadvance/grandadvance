import urllib.parse

BLOCKS = [
    (
        'FF5E18',
        22,
        65,
        [
            'Mathematician, R&D Engineer & ML Researcher',
            'Deep Learning & Neural Networks | Quant | Python | C/C++ | DSP',
        ],
    ),
    (
        'FFFFFF',
        14,
        92,
        [
            (
                'Engineer with a strong background in radio engineering and'
                ' applied mathematics,'
            ),
            (
                'backed by hands-on experience in quantitative analysis'
                ' (Quant),'
            ),
            (
                'low-level programming (C/C++), and end-to-end product'
                ' management.'
            ),
            (
                'Transitioning from EdTech entrepreneurship into Deep Learning &'
                ' Neural Networks.'
            ),
        ],
    ),
    ('FF5E18', 18, 32, ['Technical & Mathematical Stack']),
    (
        'FFFFFF',
        14,
        74,
        [
            (
                '• Math & Physics: Linear Algebra, Calculus, Probability,'
                ' Statistics, Stochastic Processes.'
            ),
            (
                '• Languages: Python (data analysis, numerical methods, ML),'
                ' C/C++ (low-level optimization).'
            ),
            (
                '• Engineering & Hardware: Digital Signal Processing (DSP), RF'
                ' & transceiver systems.'
            ),
        ],
    ),
    ('FF5E18', 18, 32, ['Engineering & R&D Experience']),
    (
        'FFFFFF',
        14,
        74,
        [
            (
                '• Quant & Algo Trading (2020–2021): Options analysis &'
                ' Black-Scholes model (32% annual return).'
            ),
            (
                '• Hardware & Embedded R&D (2015–2017): Designed & prototyped'
                ' custom RF transceiver for UAVs.'
            ),
            (
                '• Academic Foundation: Three honors degrees (Summa Cum Laude)'
                ' in Radio Engineering & Pedagogy.'
            ),
        ],
    ),
    ('FF5E18', 18, 32, ['Product & Entrepreneurial Background (EdTech)']),
    (
        'FFFFFF',
        14,
        74,
        [
            (
                '• Founder & PMM (2023–2026): Scaled full-cycle EdTech startup'
                ' (+60% revenue in 2024–2025).'
            ),
            (
                '• Impact: Automated 4 sales funnels; authored 7 courses in'
                ' Math, Python & C/C++.'
            ),
            (
                '• Teaching (17 Years): Cognitive-linguistic methodology; 800+'
                ' students (300+ 1-on-1, 500+ Stepik).'
            ),
        ],
    ),
    ('FF5E18', 18, 32, ['Focus Areas in AI & Deep Learning']),
    (
        'FFFFFF',
        14,
        74,
        [
            (
                '1. Neural Network Architectures: Mathematical foundations,'
                ' optimization & low-level deployment.'
            ),
            (
                '2. Brain-Computer Interfaces (BCI): Neural signal processing &'
                ' cybernetic bio-integration.'
            ),
            (
                '3. AI Education & DevRel: Hands-on engineering courses on'
                ' building neural networks from scratch.'
            ),
        ],
    ),
]


def main():
  api = 'https://' + 'readme-typing-svg' + '.demolab.com'
  gh = 'https://' + 'github' + '.com/grandadvance'
  out = []

  for color, size, height, lines in BLOCKS:
    q = ';'.join(urllib.parse.quote(x, safe='') for x in lines)
    dur = max(1200, max(len(x) for x in lines) * 25)
    link = (
        f'{api}?font=Fira+Code&weight=500&size={size}&duration={dur}'
        f'&pause=300&color={color}&multiline=true&repeat=false'
        f'&width=900&height={height}&lines={q}'
    )
    out.append(f'![block]({link})')

  out.append(f'\n📫 **GitHub:** [{gh}]({gh})')

  # Склеиваем через <br> без пустых строк, чтобы не было лишних отступов
  with open('README.md', 'w', encoding='utf-8') as f:
    f.write('<br>\n'.join(out))
  print('Чистый README.md (без локальных файлов) готов.')


if __name__ == '__main__':
  main()

