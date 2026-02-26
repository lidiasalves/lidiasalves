[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Orbitron&size=30&pause=1000&color=00FF7F&width=560&lines=Hello+there!+I'm+Lídia+Alves.)](https://git.io/typing-svg)

```python
from dataclasses import dataclass, asdict


@dataclass
class Developer:
	username: str
	focus: list[str]
	education: list[str]
	languages: list[str]
	learning: dict[str, list[str]]
	projects: list[str]
	about_me: dict[str, list[str]]


lidia = Developer(
	username="lidiasalves",
	focus=["Python Developer", "Data & AI Applications"],
	education=[
		"Associate's degree in Software Development @ IFB",
		"Computer Science student @ UnB",
	],
	languages=["Python", "JavaScript", "TypeScript", "Swift", "C#" ],
	learning={
		"data_stack": ["Pandas", "NumPy", "SQL", "Data Visualization", "Tableau"],
		"ml_stack": ["Machine Learning", "NLP", "LLMs"],
	},
	projects=[
		"Front-end developer and computer instructor volunteer @ Pedagoginga",
		"Python applications using LLMs for data analysis",
		"Web systems projects developed during technical degree and graduation",
	],
	about_me={
		"loves": ["Education", "Technology", "Learning by building"],
		"hobbies": ["Traveling", "Cooking", "Studying", "Music", "Dancing"],
		"looking_fwd_to": [
			"Opportunities to grow as a fullstack developer",
			"Contributing to data-driven projects",
			"Projects that connect technology, education and real-world impact",
		],
	},
)

print(asdict(lidia))
```

<!-- Ranking de Linguagens -->
<a href="https://github.com/lidiasalves">
  <img align="center" src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=lidiasalves&layout=compact&langs_count=15&theme=dracula&line_height=40&hide=css" />
</a>
