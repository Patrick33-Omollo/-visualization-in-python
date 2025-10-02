import pandas as pd
import matplotlib.pyplot as plt

# information
data = {
    "month": ["07/2019", "08/2019", "09/2019", "10/2019", "11/2019"],
    "Searches": [50, 53, 59, 56, 62],
    "Direct":   [39, 47, 42, 51, 51],
    "Social Media": [70, 80, 90, 87, 92]
}
df = pd.DataFrame(data)

# plotting
fig, ax = plt.subplots(figsize=(10,6))
x = range(len(df))
bar_width = 0.25

#  colors
ax.bar([p - bar_width for p in x], df["Searches"], 
       width=bar_width, label="Searches", color="skyblue")

ax.bar(x, df["Direct"], 
       width=bar_width, label="Direct", color="orange")

ax.bar([p + bar_width for p in x], df["Social Media"], 
       width=bar_width, label="Social Media", color="seagreen")

# title and leblings
ax.set_xlabel("Months")
ax.set_ylabel("Visitors (in thousands)")
ax.set_title(" BARCHART FOR VISITORS BY WEB TRAFFIC SOURCES")
ax.set_xticks(x)
ax.set_xticklabels(df["month"])
ax.legend()


for i in x:
    ax.text(i - bar_width, df["Searches"].iloc[i] + 1, str(df["Searches"].iloc[i]), ha='center')
    ax.text(i, df["Direct"].iloc[i] + 1, str(df["Direct"].iloc[i]), ha='center')
    ax.text(i + bar_width, df["Social Media"].iloc[i] + 1, str(df["Social Media"].iloc[i]), ha='center')

plt.tight_layout()
plt.savefig("traffic_visualization_colored.png")
plt.show()
