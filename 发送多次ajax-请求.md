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