# Welcome to the csaf wiki!


## JSON CSAF schema
{ 
  "title": "CSAF",
  "type": "object",
  "properties": {
    "Device": {
      "type": "object",
      "properties": {
        "vendor": {
          "type": "string"
        },
        "product": {
          "type": "string"
        },
        "version": {
          "type": "string"
        },
        "OS": {
          "type": "string"
        },
        "module": {
          "type": "string"
        },
        "feature": {
          "type": "string"
        },
        "device_name": {
          "type": "string"
        },
        "device_IP": {
          "type": "string"
        },
      },
    },
    "Priority": {
      "type": "object",
      "properties": {
        "severity": {
           "type": "string"
        },
        "credibility": {
           "type": "string"
        },
        "relevance": {
           "type": "string"
        },
      },
    },
    "Alert": {
      "type": "object",
      "properties": {
        "time": {
          "type": "string"
        },
        "category": {
          "type": "array",
          "items": {
            "type": "string"
          },
        },
        "name": {
          "type": "string"
        },
        "Domain": {
          "type": "string"
        },
        "region": {
          "type": "string"
        },
        "target": {
          "type": "array",
          "items": {
            "type": "string"
          },
        },
        "artifacts": {
          "type": "object",
          "properties": {
            "username": {
              "type": "string"
            },
            "src_IP": {
              "type": "string"
            },
            "src_port": {
              "type": "string"
            },
            "dst_IP": {
              "type": "string"
            },
            "dst_port": {
              "type": "string"
            },
            "domain": {
              "type": "string"
            },
            "url": {
              "type": "string"
            },
            "hash": {
              "type": "string"
            },
            "process": {
              "type": "string"
            },
            "filename": {
              "type": "string"
            },
            "registry_key": {
              "type": "string"
            },
            "sender": {
              "type": "string"
            },
          },
        },
        "status": {
          "type": "string"
        },
        "rawData": {
          "type": "string"
        },
        "associated_events": {
          "type": "object",
          "properties": {
            "time": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "target": {
              "type": "array",
              "items": {
                "type": "string"
              },
            },
            "artifacts": {
              "type": "object",
              "properties": {
                "username": {
                  "type": "string"
                },
                "src_IP": {
                  "type": "string"
               },
                "src_port": {
                  "type": "string"
                },
                "dst_IP": {
                  "type": "string"
                },
                "dst_port": {
                  "type": "string"
                },
                "domain": {
                  "type": "string"
                },
                "url": {
                  "type": "string"
                },
                "hash": {
                  "type": "string"
                },
                "process": {
                  "type": "string"
                },
                "filename": {
                  "type": "string"
                },
                "registry_key": {
                  "type": "string"
                },
                "sender": {
                  "type": "string"
                },
              },
            },
            "count": {
              "type": "number"
            },
            "rawData": {
              "type": "string"
            }
          }
        }
      }
    }
  }
}


{
  "title": "CSAF",
  "type": "object",
  "properties": {
    "Device": {
      "type": "object",
      "properties": {
        "vendor": {
          "type": "string"
        },
        "product": {
          "type": "string"
        },
        "version": {
          "type": "string"
        },
        "OS": {
          "type": "string"
        },
        "module": {
          "type": "string"
        },
        "feature": {
          "type": "string"
        },
        "device_name": {
          "type": "string"
        },
        "device_IP": {
          "type": "string"
        },
      },
    },
    "Priority": {
      "type": "object",
      "properties": {
        "severity": {
           "type": "string"
        },
        "credibility": {
           "type": "string"
        },
        "relevance": {
           "type": "string"
        },
      },
    },
    "Alert": {
      "type": "object",
      "properties": {
        "time": {
          "type": "string"
        },
        "category": {
          "type": "array",
          "items": {
            "type": "string"
          },
        },
        "name": {
          "type": "string"
        },
        "Domain": {
          "type": "string"
        },
        "region": {
          "type": "string"
        },
        "target": {
          "type": "array",
          "items": {
            "type": "string"
          },
        },
        "artifacts": {
          "type": "object",
          "properties": {
            "username": {
              "type": "string"
            },
            "src_IP": {
              "type": "string"
            },
            "src_port": {
              "type": "string"
            },
            "dst_IP": {
              "type": "string"
            },
            "dst_port": {
              "type": "string"
            },
            "domain": {
              "type": "string"
            },
            "url": {
              "type": "string"
            },
            "hash": {
              "type": "string"
            },
            "process": {
              "type": "string"
            },
            "filename": {
              "type": "string"
            },
            "registry_key": {
              "type": "string"
            },
            "sender": {
              "type": "string"
            },
          },
        },
        "status": {
          "type": "string"
        },
        "rawData": {
          "type": "string"
        },
        "associated_events": {
          "type": "object",
          "properties": {
            "time": {
              "type": "string"
            },
            "name": {
              "type": "string"
            },
            "target": {
              "type": "array",
              "items": {
                "type": "string"
              },
            },
            "artifacts": {
              "type": "object",
              "properties": {
                "username": {
                  "type": "string"
                },
                "src_IP": {
                  "type": "string"
               },
                "src_port": {
                  "type": "string"
                },
                "dst_IP": {
                  "type": "string"
                },
                "dst_port": {
                  "type": "string"
                },
                "domain": {
                  "type": "string"
                },
                "url": {
                  "type": "string"
                },
                "hash": {
                  "type": "string"
                },
                "process": {
                  "type": "string"
                },
                "filename": {
                  "type": "string"
                },
                "registry_key": {
                  "type": "string"
                },
                "sender": {
                  "type": "string"
                },
              },
            }
            "count": {
              "type": "number"
            },
            "rawData": {
              "type": "string"
            }
          }
        }
      }
    }
  }
}
