要先把执行信息写入到文件，然后再另外读取文件信息

function hint() {

        $.ajax({

            url: "{% url '' %}",

            type: "GET",

            data: {},

            beforeSend: function (XMLHttpRequest) {
            },
            success: function (e) {
                if (条件) {
                    hint()
                }
            },
            complete: function () {
            }
        })
    }