Generally the [PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/) is a good reference; look into a PEP linting program for your editor. Here are some additional hints specific to Pandas.

### 1. Give names to your columns

`read_counts[row, 1]` is harder to understand than `read_counts[row, SAMPLE_ID]`. 

This also brings up the point of defining column header strings in CONSTANT_VARIABLES, so that the same string value can be referenced from multiple places in the code. 

### 2. Avoid `df = pd.DataFrame({...})`

I'm not 100% sure on this one, but it feels like there's rarely a case when you need to create a new data frame in the code. Data will almost always come from other existing sources, and can usually be turned into whatever format you want through a combination of reshaping, grouping, merging, or subsetting. 

### 3. For loops are so 00s
Instead of:
```
for method in all_methods:
    curr_table = tbl[tbl['method'] == method]
    for sample in all_samples:
        curr_loc = curr_table['sample'] == sample
        curr_avg = np.mean(curr_table.loc[curr_loc, 'coverage'])
```
Try:
```
df.groupby(['method', 'sample']).mean()
```
Code is good, but in general, less code, and less indentation is probably preferable

### 4. There's a better way
Pandas and numpy have solved like every possible imaginable change you could want from the data. For example, let's say you want to get the average coverage for each sample, for each collapsing method, and group into bins.

Instead of this:
```
all_bins = np.arange(round(min_gc - np.mod(min_gc, 0.05), 2), round(max_gc + 0.1 - np.mod(max_gc, 0.05), 2), 0.05)

for method in all_methods:
    curr_table = tbl[tbl['method'] == method].copy()

    for sample in all_samples:
        curr_loc = curr_table[SAMPLE_ID_COLUMN] == sample

        curr_avg = np.mean(curr_table.loc[curr_loc, 'coverage'])

        if (curr_avg == 0):
                curr_table.loc[curr_loc, 'coverage_norm'] = [0] * len(curr_table.loc[curr_loc, 'coverage'].values)
            else:
                curr_table.loc[curr_loc, 'coverage_norm'] = curr_table.loc[curr_loc, 'coverage'].values / curr_avg

        for bin_idx in range(0, len(all_bins) - 1):

            gt_boolv = (curr_table['gc'] >= all_bins[bin_idx])
            lt_boolv = (curr_table['gc'] < all_bins[bin_idx + 1])

            cur_coverages = curr_table[gt_boolv & lt_boolv]['coverage_norm']
            avg_cov = np.mean(cur_coverages)

            newDf = pd.DataFrame({
                'method': [method],
                'gc_bin': [all_bins[bin_idx]],
                'coverage': [avg_cov]
            })

            final_bins_table = pd.concat([final_bins_table, newDf])

    return final_bins_table
```
Try:
```
all_bins = np.arange(start, stop, step=0.05)
tbl['gc_bin'] = pd.cut(tbl['gc'], all_bins)
means = tbl.groupby(['gc_bin', 'method', SAMPLE_ID_COLUMN]).transform(np.mean)
tbl['coverage_norm'] = np.divide(tbl['coverage'], means['coverage'] + EPSILON)
```