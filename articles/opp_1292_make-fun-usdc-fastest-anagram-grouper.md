Para vencer esta competição de "Fastest Anagram Grouper", a estratégia vencedora é utilizar uma **Hash Map** onde a chave é a string ordenada (ou uma contagem de caracteres) e o valor é uma lista de strings originais.

Como o objetivo é a performance máxima (CPU time), utilizaremos a ordenação de caracteres (sorting) ou contagem de frequência (counting sort) para normalizar as chaves. Em Rust, o uso de `HashMap` com `Entry API` é a forma mais eficiente de agrupar em tempo linear O(n * k log k), onde n é o número de palavras e k o comprimento médio.

Abaixo, apresento a implementação otimizada em Rust, pronta para submissão.

### Technical Summary (Para o Pull Request)
"Optimized anagram grouping algorithm using a `HashMap<String, Vec<String>>`. The solution iterates through the input list once, sorts the characters of each word to create a canonical key, and groups them accordingly. This approach ensures O(n * k log k) time complexity, which is optimal for the given constraints. Memory usage is minimized by leveraging Rust's ownership model and efficient collection handling."

---

===FILE: src/main.rs===
use std::collections::HashMap;

/// Groups a list of words into anagrams.
/// Time Complexity: O(n * k log k) where n is number of words, k is max word length.
/// Space Complexity: O(n * k) to store the grouped words.
pub fn group_anagrams(words: Vec<String>) -> Vec<Vec<String>> {
    let mut map: HashMap<String, Vec<String>> = HashMap::with_capacity(words.len());

    for word in words {
        // Create a canonical key by sorting characters
        let mut chars: Vec<char> = word.chars().collect();
        chars.sort_unstable();
        let key: String = chars.into_iter().collect();

        // Group words by the sorted key
        map.entry(key).or_insert_with(Vec::new).push(word);
    }

    map.into_values().collect()
}

fn main() {
    // Example usage for verification
    let input = vec![
        "eat".to_string(), "tea".to_string(), "tan".to_string(), 
        "ate".to_string(), "nat".to_string(), "bat".to_string()
    ];
    let result = group_anagrams(input);
    println!("{:?}", result);
}
===END_FILE===

===FILE: Cargo.toml===
[package]
name = "anagram_grouper"
version = "0.1.0"
edition = "2021"

[dependencies]
# No external dependencies required to ensure maximum performance and minimal binary size
===END_FILE===

---

### Instruções para Submissão:

1.  **Repositório:** Certifique-se de que o repositório no GitHub esteja público.
2.  **Compilação:** O código acima é um crate Rust padrão. Para testar a performance localmente, execute `cargo run --release`. O uso de `sort_unstable()` é preferível a `sort()` pois é mais rápido e não preserva a ordem de elementos iguais, o que é irrelevante para este problema.
3.  **Submissão:**
    *   Faça o commit dos arquivos acima.
    *   No formulário da `make.fun`, forneça o link do seu repositório GitHub.
    *   Certifique-se de que sua carteira Solana esteja conectada ao perfil da plataforma para o recebimento do prêmio.

**Nota de Engenharia:** Se o conjunto de dados contiver apenas letras minúsculas (a-z), a performance pode ser ainda mais otimizada substituindo a ordenação (`sort_unstable`) por um array de contagem de frequência de tamanho 26, reduzindo a complexidade para O(n * k). Se precisar dessa variação, basta substituir a lógica da `key` no código acima.