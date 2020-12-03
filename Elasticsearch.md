# Introduction
[Elasticsearch](https://www.elastic.co) is a distributed search and analytics engine used by the AccessMyResearch project.

It is used to store research paper information as documents that become easily and quickly searchable.
> See the [Elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) to learn how to use it.

# Getting Started
There are no extra steps, Elasticsearch is handled through Docker. Docker runs the Elasticsearch v7.9.2 image.

Locally Elasticsearch runs at `localhost:9200`

# In the Project
Elasticsearch is used in the Python database scrapers as well as in `src\views\SearchResults.vue`. The Python scrapers clean data from 3rd parties and puts it in an Elasticsearch instance while the front end searches and filters indexed results.

# Useful Elasticsearch URLs
| URL | Description |
| --- | --- |
| `http://localhost:9200/_nodes?pretty` | Provides a description about Elasticsearch itself such as number of nodes, path, operating system, thread pool, and other settings |
| `http://localhost:9200/_search` | Gives a brief overview of data on Elasticsearch, such as how many documents have been indexed |
| `http://localhost:9200/{index}` | Gives a brief description about the specific about the index, such as mappings, properties, and settings |
| `http://localhost:9200/{index}/_doc/{id}` | Returns the information of a single document and all its properties |

# References and Documentation
| Tool | Version | Link |
| --- | --- | --- |
| Elasticsearch (NPM module) | 16.7.1 | `https://github.com/elastic/elasticsearch-js` <br/> `https://www.elastic.co/guide/en/elasticsearch/client/javascript-api/current/index.html` |
| Elasticsearch | 7.9.2 | `https://www.elastic.co/guide/en/elasticsearch/reference/current/release-notes-7.9.2.html` |

# What's Next?
1. **[Testing with Jest](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Testing-with-Jest)**
1. **[Solving Common Issues](https://github.com/AccessMyResearch/AccessMyResearch/wiki/Solving-Common-Issues)**