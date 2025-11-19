DSA
Plagiarism Detection 
import java.io.*;
import java.util.*;
import java.util.regex.*;

public class PlagiarismDetector {

    // --- Text preprocessing: lowercase, remove punctuation, split into words ---
    public static List<String> preprocess(String text) {
        text = text.toLowerCase();
        text = text.replaceAll("[^a-z\\s]", ""); // keep only letters and spaces
        String[] words = text.split("\\s+");
        return Arrays.asList(words);
    }

    // --- Create n-grams (e.g., 3-word sequences) ---
    public static Set<String> getNGrams(List<String> words, int n) {
        Set<String> ngrams = new HashSet<>();
        for (int i = 0; i < words.size() - n + 1; i++) {
            StringBuilder sb = new StringBuilder();
            for (int j = 0; j < n; j++) {
                if (j > 0) sb.append(" ");
                sb.append(words.get(i + j));
            }
            ngrams.add(sb.toString());
        }
        return ngrams;
    }

    // --- Compute Jaccard Similarity ---
    public static double jaccardSimilarity(Set<String> set1, Set<String> set2) {
        Set<String> intersection = new HashSet<>(set1);
        intersection.retainAll(set2);

        Set<String> union = new HashSet<>(set1);
        union.addAll(set2);

        if (union.size() == 0) return 0.0;

        return ((double) intersection.size() / union.size()) * 100;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("===============================================");
        System.out.println("     CONSOLE-BASED PLAGIARISM DETECTOR");
        System.out.println("===============================================");

        System.out.print("\nEnter first file name (e.g., file1.txt): ");
        String file1 = scanner.nextLine();

        System.out.print("Enter second file name (e.g., file2.txt): ");
        String file2 = scanner.nextLine();

        try {
            // --- Read both files ---
            String text1 = readFile(file1);
            String text2 = readFile(file2);

            // --- Preprocess text ---
            List<String> words1 = preprocess(text1);
            List<String> words2 = preprocess(text2);

            // --- Create n-grams ---
            Set<String> ngrams1 = getNGrams(words1, 3);
            Set<String> ngrams2 = getNGrams(words2, 3);

            // --- Compute Similarity ---
            double similarity = jaccardSimilarity(ngrams1, ngrams2);

            System.out.println("\nProcessing files...");
            System.out.printf("\nSimilarity Score: %.2f%%\n", similarity);

            // --- Verdict ---
            if (similarity >= 70) {
                System.out.println("Verdict: HIGH SIMILARITY (Possible Plagiarism)");
            } else if (similarity >= 40) {
                System.out.println("Verdict: MODERATE SIMILARITY");
            } else {
                System.out.println("Verdict: LOW SIMILARITY (Likely Original Work)");
            }

            System.out.println("\n--- End of Analysis ---");

        } catch (IOException e) {
            System.out.println("\nError: Could not read one or both files. Please check filenames.");
        }
    }

    // --- Helper method to read file contents ---
    public static String readFile(String filename) throws IOException {
        StringBuilder content = new StringBuilder();
        try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
            String line;
            while ((line = br.readLine()) != null) {
                content.append(line).append(" ");
            }
        }
        return content.toString();
    }
}
