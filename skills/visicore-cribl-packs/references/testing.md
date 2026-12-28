# Testing

Test the exported `.crbl` file the way Cribl does:

1. Import it into a clean Cribl environment.
2. Run each sample file through its Pipeline and check the result.
3. Clone each Source you can, turn on the clone, and check the events in
   **Live Data**.
4. Before you merge, import the pushed branch with **Import from Git** too. Enter
   the repository's URL, and the branch under **Branch or tag**.

Without access to the product, replay its events instead. Save a sample as a
[Datagen file][datagen], and add a Datagen Source for it in your test
environment. Never ship that Source, and never use its events as samples.

[datagen]: https://docs.cribl.io/stream/datagens/
