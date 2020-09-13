
	settings = {'MODULE': 'STATS',
				'MODULE_SETTINGS': {
					'AUTO': False,
					'data': {'preprocessing': {
											   'AUTO': False,
											   'fillna': 'mean',
											   'encoding': 'label_encoding',
											   'scaling': False
											  },
							'path': 'winequality-white.csv'
							},
					'metrics': {
						'AUTO': False,
						'count': True,
						'mean': True,
						'std': True,
						'max': True,
						'min': True,
						'25%': True,
						'50%': True,
						'75%': True
					},
					'grahics': {
						'AUTO': False,
						'linear': True,
						'log': True,
						'corr': True,
						'heatmap': True,
						'scatter': True,
						'hist': True,
						'box': True
					}
				}
				}


'AUTO': {True, False}

'fillna': {'mean', 0, 'median', 'dropcols', 'droprows'}

'encoding': {'dummy_encoding', 'label_encoding', 'one_hot_encoding', 'binary_encoding'}