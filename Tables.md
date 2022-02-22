## multirow and multicol

```julia
print2tex(μ, σ, ["A", "B"], ["a", "b"], ["1","2","3"], ["x", "y"], file = joinpath(@__DIR__, "tables/table.tex"))
```

![image](https://user-images.githubusercontent.com/13688320/155059418-60e46e77-7dfb-4748-ae14-fc7a4a758e72.png)

## multirow and multicol with other cols

```julia
print2tex(μ, σ, ["A", "B"], ["a", "b"], ["1","2","3"], ["x", "y"], file = filepath, other_cols = others, other_col_names = ["other"], other_cols_σ = others_σ)
```

![image](https://user-images.githubusercontent.com/13688320/155059488-ea9f7917-839f-41c1-9e9c-d0dd2b01f405.png)
