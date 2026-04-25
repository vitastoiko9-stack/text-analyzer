with open("text.txt", "r", encoding="utf-8") as f:
    lines_count = 0
    words_count = 0
    longest_word = ""

    for line in f:
        lines_count += 1

        words = line.split()
        words_count += len(words)

        for word in words:
            if len(word) > len(longest_word):
                longest_word = word

result = (
    f"ANALYSIS REPORT\n"
    f"-----------------\n"
    f"Lines: {lines_count}\n"
    f"Words: {words_count}\n"
    f"Longest word: {longest_word}\n"
)

print(result)

with open("report.txt", "w", encoding="utf-8") as f:
    f.write(result)
