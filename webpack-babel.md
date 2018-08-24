4.npm i babel-loader babel-core babel-preset-env babel-preset-react --save-dev

5.create webpack.config.js file
                const path = require('path');

                    module.exports = {
                        mode: "production",
                        entry: './src/App.js',
                        output: {
                            path: path.resolve(__dirname, 'dist'),
                            filename: 'bundle.js'
                        },
                        module: {
                            rules: [
                                { test: /\.js$/, exclude: /node_modules/, use: "babel-loader" }
                            ]
                        }
                    }
6. them file .babelrc noi dung
                {
                    "presets": [
                        "env",
                        "react"
                    ]
                }