Els primers 3 apartats no han suposat gaire problema ja que són els més basics.
Per l'apartat 4 he fet servir la var options_data = cards:2, dificulty:"hard" i var sjon = localStorage... per recuperar els parells de cartes i a la part del created he afegit this.num_cards = options_data.cards;

Per l'apartat 5 de la dificultat, he afegit dues variables "temps" i "dificultatlvl" que despres amb un switch agafaran certs valors depenent de la dificutat, per defecte estan en dificultat normal. Amb aquestes variable podem fer que el temps en què es mostren les cartes i la penalització per error sigui diferent per a cada dificultat.

Com a problemes, m'he trobat que al principi sobretot anava molt perdut i m'ha costat agafar el ritme, a partir d'aquí tot a anat bé fins el final, quan no em funcionava i he hagut d'estar constantment mirant l'inspecciona del Chrome per poder-ho solucionar tot.