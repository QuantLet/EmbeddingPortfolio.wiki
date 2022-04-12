# Intro

For autoencoder training modify the `config/ae_config.py` and for NMF training, `config/nmf_config.py`.
The training configuration parameters are shared for ae and nmf config, but of course nmf config has less configuration.

# Parameters



- `dataset`: name of dataset, 'dataset1' or 'dataset2'
- `show_plot`: boolean
- `save`: boolean: save the result
- `nmf_model`: path to nmf model weights
- `resample`: dict, resample method, ex:

```
resample = {
    'method': 'nbb',
    'where': ['train'],
    'block_length': 60,
    'when': 'each_epoch'
}
```

- `seed`: Optional, random seed
- `encoding_dim`: int, encoding dimension
- `batch_normalization`: boolean, perform batch normalization after encoding
- `uncorrelated_features`: boolean, use uncorrelated features constraint
- `weightage`: float, uncorrelated features constraint penalty
- `ortho_weightage`: float, orthogonality constraint penalty
- `l_name`: string, regularization (follow keras names`: 'l1')
- `l`: float, regularization penalty
- `activation`: string, activation function (follow keras names`: 'relu')
- `features_config = None
- `model_name`: string
- `scaler_func`: dict, scaler method`:
```
{
    'name'`: 'StandardScaler'
}
```
- `model_type`: string, ('ae_model')
- `learning_rate`: float, learning rate
- `epochs`: int, number of epochs
- `batch_size`: int
- `val_size`: int, Optional
- `test_size`: int, 0
- `label_param`: Optional
- `rescale`: Optional
- `activity_regularizer`: Optional
- `kernel_initializer`: tf.keras.initializers
- `kernel_regularizer`: tf.keras.regularizers, use orthogonality`:
```
WeightsOrthogonality(
    encoding_dim,
    weightage=ortho_weightage,
    axis=0,
    regularizer={'name'`: l_name, 'params'`: {l_name`: l}}
)
```
- `callback_activity_regularizer`: boolean, use callback (False)
- `kernel_constraint`: tf.keras.constraints, use `NonNegAndUnitNorm(max_value=1., axis=0)`
- `callbacks`: Dict, keras callbacks, ex`:
```
callbacks = {
    'EarlyStopping'`: {
        'monitor'`: 'val_loss',
        'min_delta'`: 1e-3,
        'mode'`: 'min',
        'patience'`: 100,
        'verbose'`: 1,
        'restore_best_weights'`: True
    }
}
```
- `data_specs`: Dict[Dict], with keys 0, 1, 2, ..., N, for each cv fold  with keys, 'start', 'val_start', 'test_start' (Optional) and 'end', ex`:

```
data_specs = {
    0`: {
        'start'`: '2016-06-30',
        'val_start'`: '2019-11-13',
        'test_start'`: '2019-12-12',
        'end'`: '2020-01-11'
    },
    1`: {
        'start'`: '2016-06-30',
        'val_start'`: '2019-12-13',
        'test_start'`: '2020-01-12',
        'end'`: '2020-02-11'
    }
}
```
